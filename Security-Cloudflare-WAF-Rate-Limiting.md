# OnMaru 백엔드 방어선 구축기: 왜 우리는 단일 서버 앞단에 Cloudflare Rate Limiting을 도입했을까?

> **작성일**: 2026-11-09  
> **카테고리**: `Security` / `Architecture`  
> **태그**: `Cloudflare`, `WAF`, `Rate-Limiting`, `DDoS`, `Spring-Boot`, `Vercel`

---

## 들어가며: 초당 수십 번의 광클, 우리 서버는 버틸 수 있을까?

새로운 서비스를 기획하고 API를 한 땀 한 땀 구현하다 보면, 자연스럽게 "기능이 잘 도는가?"에 집중하게 됩니다. 온마루(OnMaru) 프로젝트 역시 모듈형 모놀리스 구조 위에 견고한 도메인 경계를 세우고, 카카오 OAuth 뒤에 Opaque Session을 숨기며 내부 서비스 간 인증 토큰을 검증하는 등 비즈니스 로직과 권한 설계에 많은 공을 들였습니다.

그런데 문득 이런 생각이 들었습니다. 만약 악의를 품은 사용자가 curl 스크립트를 짜서 초당 100번, 400번씩 API를 두드리거나, 일반 사용자가 답답한 마음에 새로고침과 버튼을 미친 듯이 광클한다면 우리 서버는 어떻게 될까요..? 

현재 온마루의 Spring Boot 백엔드는 단일 인스턴스로 배포되어 있습니다. Tomcat의 기본 worker thread pool(보통 200개 안팎) 환경에서, 무거운 DB 쿼리나 AI 여정 생성 로직을 물고 있는 엔드포인트에 동시 요청이 쏟아지면 스레드는 금세 고갈(Thread Starvation)되고 맙니다. 결국 정상적인 다른 사용자들의 요청까지 타임아웃이 나며 서버 전체가 픽픽 쓰러지는 대참사가 벌어질 수밖에 없겠다는 위기감이 들었습니다.

이번 글에서는 우리가 직면했던 이 문제를 어떻게 정의했고, 왜 백엔드 애플리케이션 코드가 아닌 에지(Edge) 계층의 Cloudflare를 방어선으로 선택했는지, 그리고 그 과정에서 마주했던 도메인 충돌 트러블슈팅과 최종 아키텍처를 공유해 보고자 합니다.

---

## 계층별 방어 전략과 트레이드오프: 어디서 막아야 가장 효율적인가?

무차별적인 트래픽 폭주를 막는 방법(Rate Limiting & Anti-DDoS)은 여러 계층에서 고민해 볼 수 있었습니다. 저희는 크게 세 가지 대안을 테이블 위에 올려두고 비교해 보았습니다.

```mermaid
flowchart LR
    User["사용자 / 공격자"]
    
    subgraph Edge["Edge Layer (Cloudflare)"]
        CF["Cloudflare WAF / Rate Limiter"]
    end
    
    subgraph Infra["Host / Web Server"]
        Nginx["Nginx (limit_req)"]
    end
    
    subgraph App["Application Layer (Spring Boot)"]
        Bucket["Bucket4j + Redis"]
    end

    User -->|1. 에지에서 조기 차단| CF
    CF -->|통과된 정상 트래픽| Nginx
    Nginx -->|리버스 프록시| Bucket
```
*계층별 Rate Limiting 비교: 요청이 애플리케이션 깊숙이 들어올수록 컴퓨팅 비용이 기하급수적으로 증가합니다.*

### 1. 프론트엔드 레벨 (UI 디바운스 및 버튼 비활성화)
가장 먼저 떠오르는 건 버튼 클릭 시 로딩 상태(`disabled`)를 걸거나 디바운스(Debounce)/쓰로틀링(Throttle)을 적용하는 방법입니다. 물론 일반 사용자의 단순한 더블 클릭 실수를 막는 데는 훌륭합니다. 하지만 개발자 도구의 콘솔이나 Postman, curl 스크립트로 날리는 직접적인 HTTP 요청 앞에서는 아무런 방어 능력이 없습니다.

### 2. 백엔드 애플리케이션 레벨 (Bucket4j + Redis)
Spring Boot 애플리케이션 내부에 Token Bucket 알고리즘 라이브러리인 Bucket4j를 심고, Redis를 중앙 상태 저장소로 두어 유저 ID나 IP 단위로 처리율을 제한하는 방식입니다. 정교하게 유저 권한별(Free 유저 vs Premium 유저) 쿼터를 나누기에는 최적의 선택지입니다. 

하지만 **"네트워크 I/O 비용과 톰캣 스레드 점유"**라는 치명적인 한계가 있었습니다. 공격 트래픽이 일단 우리 EC2 인스턴스의 네트워크 카드를 타고 들어와 톰캣 스레드를 하나 배정받은 뒤에야 "너 429 Too Many Requests야!" 하고 튕겨내는 구조이기 때문입니다. 초당 수백~수천 건이 몰리면 방어 로직을 실행하는 것 자체만으로도 CPU와 메모리가 고갈됩니다.

### 3. 에지 WAF 레벨 (Cloudflare Proxy & Rate Limiting)
요청이 우리 AWS 인프라 근처에도 오기 전에, 전 세계에 분산된 Cloudflare CDN 에지 서버가 앞단에서 트래픽을 먼저 맞이하는 구조입니다. 

* **실제 서버 IP 은닉**: DNS 쿼리 시 우리 EC2의 실제 퍼블릭 IP(`13.125.x.x`)가 완전히 숨겨지고 Cloudflare 애니캐스트 IP가 노출됩니다.
* **컴퓨팅 비용 제로화**: 기준치를 넘는 비정상 트래픽은 Cloudflare 에지 서버에서 즉시 차단(Block)되므로, 우리 백엔드 서버는 CPU나 대역폭을 0.001%도 쓰지 않습니다.
* **비용의 압도적 효율성**: 초기 스타트업 및 사이드 프로젝트 단계에서 Cloudflare 무료 플랜(Free Plan)은 무제한 L3/L4 DDoS 방어와 기본 Rate Limiting 규칙 1개를 0원에 제공합니다.

| 비교 항목 | 프론트엔드 UI 방어 | 백엔드 Bucket4j+Redis | Cloudflare Edge 방어 |
| :--- | :--- | :--- | :--- |
| **방어 위치** | 사용자 브라우저 | Spring Boot 서블릿 필터 | 전 세계 Cloudflare Anycast CDN 에지 |
| **스크립트/봇 공격 방어** | 불가능 | 가능 (서버 부하 동반) | **완벽 차단 (서버 부하 0)** |
| **서버 자원(CPU/스레드) 소모** | 없음 | 트래픽 유입량에 비례해 급증 | **전혀 소모되지 않음** |
| **원본 IP 은닉 여부** | 노출됨 | 노출됨 | **완벽 은닉 (DDoS 원천 차단)** |
| **운영 및 인프라 비용** | 0원 | Redis 인프라 유지 비용 | **0원 (Free Tier 활용)** |

결론은 명확했습니다. 우리처럼 단일 인스턴스로 백엔드를 운영하는 환경에서는 **"애플리케이션 안으로 매크로 트래픽을 들여보내는 순간 이미 패배한 게임"**이었기 때문에, 가장 앞단인 에지 레벨에 방패를 세우기로 결정했습니다.

---

## 아키텍처 설계와 트러블슈팅: 프론트엔드와 백엔드의 분리 격리

아이디어는 간단해 보였지만, 실제로 적용하는 과정에서 아주 중요한 아키텍처적 고민과 마주하게 되었습니다. 바로 **"도메인 하나(`onmaru.site`) 아래에 프론트엔드와 백엔드가 공존하고 있다"**는 점이었습니다.

처음 Cloudflare에 도메인을 연동했을 때, Cloudflare는 기본적으로 모든 서브도메인(`onmaru.site`, `www`, `staging`, `api`)에 프록시(주황색 구름 ☁️)를 켜려고 했습니다. 

```mermaid
graph TD
    Client["브라우저 / 클라이언트"]
    
    subgraph DNS_Routing["DNS 분기 전략"]
        CF_Edge["api.onmaru.site (Proxied ☁️)"]
        Direct_FE["onmaru.site / www (DNS Only ☁️)"]
        Direct_Staging["staging.onmaru.site (DNS Only ☁️)"]
    end
    
    subgraph Targets["실제 호스팅 대상"]
        SpringBE["AWS EC2 (Spring Boot 8080)"]
        VercelProd["Vercel Production"]
        VercelStaging["Vercel Staging"]
    end

    Client -->|API 호출| CF_Edge
    CF_Edge -->|WAF 검사 통과 후 포워딩| SpringBE
    
    Client -->|웹 화면 접속| Direct_FE
    Direct_FE -->|직접 연결| VercelProd
    
    Client -->|개발/테스트 접속| Direct_Staging
    Direct_Staging -->|직접 연결| VercelStaging
```
*온마루의 DNS 트래픽 라우팅: 백엔드 API만 선별적으로 에지 보호막을 씌우고, Vercel 정적 호스팅은 간섭 없이 직결합니다.*

### 숨겨진 함정: Vercel과 Cloudflare의 이중 프록시 충돌
온마루의 프론트엔드는 Vercel을 통해 배포되고 있었습니다. Vercel 역시 자체적으로 글로벌 Anycast 엣지와 Let's Encrypt 기반 자동 SSL 갱신 체계를 가지고 있습니다. 

만약 프론트엔드 레코드까지 Cloudflare 주황색 구름(Proxied)을 켜게 되면, **[브라우저] → [Cloudflare SSL] → [Vercel SSL]**이라는 기묘한 이중 프록시 구조가 형성됩니다. 이 경우 SSL Handshake 과정에서 암호화 모드가 조금만 어긋나도 브라우저는 악명 높은 `ERR_TOO_MANY_REDIRECTS`(무한 리디렉션) 에러를 뿜으며 먹통이 됩니다.

또한, 개발자들이 수시로 배포하고 확인해야 하는 `staging.onmaru.site`에까지 WAF 캐싱이나 Rate Limiting이 걸려버리면 개발 중 API 테스트나 Swagger 조회가 차단되는 불편함이 생깁니다.

### 해결책: 백엔드 API 단독 프록시 (Selective Proxying)
우리는 실무 표준 패턴을 채택하여 DNS 레코드의 역할을 칼같이 분리했습니다:

1. **`api.onmaru.site` (A 레코드)**: 
   * **`Proxied` (주황색 구름 ☁️ ON)**
   * 진짜 방어가 필요한 Spring 백엔드 통로만 Cloudflare 네트워크를 거치도록 강제합니다. 실제 EC2 IP는 인터넷에서 완벽히 증발합니다.
2. **`onmaru.site` / `www` / `staging` (A & CNAME 레코드)**: 
   * **`DNS only` (회색 구름 ☁️ OFF)**
   * Cloudflare는 순수한 네임서버(DNS Resolver) 역할만 수행하고, 트래픽은 Vercel 에지로 100% 다이렉트 바이패스됩니다. 이중 SSL 충돌 위험을 원천 차단했습니다.

---

## 10초당 45회: 세밀한 WAF Rate Limiting 룰 정의

네임서버를 가비아에서 Cloudflare로 안전하게 이전한 후, WAF(Web Application Firewall) 섹션에서 단 하나의 핵심 규칙을 배포했습니다.

```http
When incoming requests match:
  starts_with(http.request.uri.path, "/api")
With the same characteristics:
  IP
When rate exceeds:
  45 requests per 10 seconds
Then take action:
  Block (Duration: 10 seconds)
```

이 규칙이 의미하는 바는 매우 실용적입니다:
* **대상 경로**: 프론트 정적 자산(CSS, 이미지)이 아닌, 실제 DB와 비즈니스 로직을 소모하는 `/api/*` 경로만 정확히 타겟팅합니다.
* **임계치 산정**: 정상적인 사람이 UI를 아무리 빠르게 탐색하더라도 10초 동안 45개 이상의 순수 비동기 API 요청을 유의미하게 발생시키기는 어렵습니다. 반면 매크로나 무한 루프 버그는 단 1~2초 만에도 수십 개를 쏟아냅니다. 따라서 오탐(False Positive)을 최소화하면서도 봇 트래픽은 확실히 쳐낼 수 있는 최적의 스위트 스팟(Sweet Spot)으로 45회를 설정했습니다.
* **즉시 차단 및 쿨다운**: 임계치를 넘는 순간 해당 IP는 10초간 `429 Too Many Requests` 상태로 에지에서 격리되며, 서버에는 1바이트의 부하도 전달되지 않습니다.

---

## 도입 결과 및 검증: 눈으로 확인한 변화

설정 완료 후 터미널에서 실제 도메인과 헤더 응답을 조회해 보았습니다.

```bash
# 1. DNS 조회 결과: EC2 퍼블릭 IP가 Cloudflare IP로 완벽히 대체됨
$ dig +short A api.onmaru.site
104.21.4.191
172.67.154.43

# 2. 백엔드 API 호출 시 Cloudflare 경유 및 보안 헤더 확인
$ curl -I https://api.onmaru.site/auth/csrf
HTTP/2 200 
date: Sun, 08 Nov 2026 16:28:53 GMT
content-type: application/json
server: cloudflare
x-request-id: e0dd0450-59b0-4a95-9e1a-be8535650493
set-cookie: __Host-onmaru-csrf=...; Secure; HttpOnly; SameSite=None
cf-cache-status: DYNAMIC
cf-ray: a575f40bfe63f7c3-LAX
```

응답 헤더의 `server: cloudflare`와 `cf-ray`, 그리고 내부 스프링 애플리케이션이 발급한 `x-request-id` 및 `__Host-onmaru-csrf` 쿠키가 조화롭게 내려오는 것을 확인할 수 있었습니다. 

프론트엔드(`onmaru.site`)는 Vercel을 통해 308 ➡️ 200 OK로 기존과 다름없이 매끄럽게 서빙되었고, 백엔드 API는 보이지 않는 든든한 방패 뒤에 안착했습니다.

---

## 마치며: 인프라 고민은 결국 사용자 경험을 지키기 위한 여정

"단일 서버에서 광클과 디도스를 어떻게 막을까?"라는 소박한 질문에서 출발했던 이번 작업은, 에지 프록시 계층의 분리와 DNS 라우팅에 대해 깊이 고민해 보는 좋은 계기가 되었습니다.

백엔드 애플리케이션 코드를 단 한 줄도 복잡하게 수정하지 않고, 인프라 비용을 단 1원도 추가 지출하지 않으면서도, 시스템의 가용성과 안정성을 비약적으로 끌어올릴 수 있었습니다. 

혹시 저희처럼 작은 규모의 서버 인스턴스로 서비스를 런칭하며 "누가 악의적으로 서버를 공격하면 어쩌지?" 고민하고 계신 분들이 있다면, 백엔드에 무거운 코드를 얹기 전에 도메인 앞단에 Cloudflare WAF를 먼저 배치해 보시기를 조심스럽게 추천해 드립니다!
