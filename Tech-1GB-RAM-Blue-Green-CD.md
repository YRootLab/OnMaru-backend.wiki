# 1GB RAM 환경에서 살아남는 초경량 Blue-Green 무중단 배포 구축기

> **작성일**: 2026-11-09  
> **카테고리**: `Tech` / `DevOps`  
> **관련 문서**: `infra/lightsail/README.md`  
> **태그**: `Blue-Green`, `Zero-Downtime`, `Docker-Compose`, `Nginx`, `Linux-Swap`, `OOM-Defense`

---

## 들어가며: 월 $7(1GB RAM) 서버에서 무중단 배포가 가능할까?

무중단 배포(Zero-Downtime Deployment)의 대표적인 방식은 **Blue-Green 배포**입니다. 기존 버전(Blue)이 트래픽을 처리하는 동안 새 버전(Green)을 완전히 띄워 헬스체크를 마친 뒤, 라우팅을 순간 전환(Switching)하는 방식입니다.

대기업이나 클라우드 환경에서는 보통 새 서버 인스턴스를 추가로 띄우거나 쿠버네티스 파드를 증설하여 여유 있게 전환합니다. 하지만 온마루의 운영 환경은 **AWS Lightsail Linux $7 플랜, 즉 1GB RAM 단일 인스턴스**입니다.

이 1GB 안에:
1. **Nginx** (TLS 종료 및 리버스 프록시)
2. **PostgreSQL 17 + PostGIS** (운영 데이터베이스)
3. **Spring Boot (JVM)** (비즈니스 백엔드)

이 세 프로세스가 상시 돌아가고 있습니다. 여기에 "새 버전 Spring Boot 컨테이너를 하나 더 띄워서 Blue-Green을 하겠다"고 하면 열에 아홉은 **"100% OOM(Out of Memory)으로 서버가 뻗는다"**고 말합니다.

하지만 우리는 인프라 비용을 올리지 않고도, **정교한 cgroup 자원 제약과 리눅스 Swap 메모리를 활용한 "짧게 중첩되는(Brief-Overlap) 초경량 Blue-Green CD"**를 직접 설계하여 완벽한 무중단 배포를 달성했습니다. 이 글에서는 그 구체적인 메커니즘을 소개합니다.

---

## 핵심 아이디어: 상시 2대가 아니라, "배포 순간 30초만 겹치기"

보통의 Blue-Green은 Blue와 Green 두 슬롯이 상시 켜져 있습니다. 하지만 1GB 램에서는 상시 2대를 띄우는 순간 DB와 JVM이 메모리 경합으로 OOM-Killer의 표적이 됩니다.

우리의 해결책은 **"평소에는 단 1대의 슬롯만 정상 용량으로 실행하고, 배포 트랜잭션 30~60초 동안만 비활성 슬롯을 최소 사양으로 잠깐 겹쳐 띄운 뒤 즉시 이전 슬롯을 종료한다"**는 역발상이었습니다.

```mermaid
sequenceDiagram
    autonumber
    actor CD as GitHub Actions (Deployer)
    participant Nginx as Nginx (Reverse Proxy)
    participant Blue as Spring Blue (Active: 448MB)
    participant Green as Spring Green (Inactive)
    participant OS as Linux Kernel (Swap Safety)

    Note over Blue,Green: [평상시] Blue 1대만 활성 상태
    CD->>Green: 1. 비활성 Green을 384MB, 0.55 CPU 최소 한도로 기동
    OS-->>Green: 일시적 Swap 증가 허용 (최대 192MB 캡)
    loop 최대 120초 내부 헬스체크
        CD->>Green: GET /actuator/health (내부 20~30ms 확인)
    end
    Note over CD,Nginx: Green 정상 확인! 전환 개시
    CD->>Nginx: 2. Nginx upstream 심볼릭 링크 원자적 교체 & reload
    CD->>Blue: 3. 기존 SSE 연결 드레인(Drain, 70초) 대기
    CD->>Blue: 4. 이전 슬롯(Blue) 정지(Stop)
    CD->>Green: 5. 새 슬롯(Green) 자원 한도를 정상치(448MB, 1.2 CPU)로 상향
    Note over Blue,Green: [배포 완료] Green 1대만 활성 상태 유지
```

---

## 1GB 메모리 방어를 위한 4가지 안전장치

단일 호스트 안에서 JVM 2개가 겹치는 순간은 시스템에 엄청난 메모리 압박(Memory Pressure)을 줍니다. 우리는 실패 시 서버가 다운되지 않도록 4단계의 fail-closed 방어 메커니즘을 스크립트에 구현했습니다.

### 1. Swap은 안전망이지 RAM이 아니다 (192MB 제한)
4GB 크기의 Linux Swap 파티션을 구성해 두었지만, JVM 가비지 컬렉션(GC) 중에 스왑 페이징이 지속적으로 발생하면 디스크 I/O Wait 때문에 서버가 멈춥니다. 
따라서 배포 스크립트는 **"기동 직전 대비 swap 증가량이 192MB를 초과하거나, 시스템 가용 램(`MemAvailable`)이 128MB 미만으로 떨어지면 배포 실패로 간주하고 새 컨테이너를 즉시 강제 종료"**하도록 안전 하한선을 강제했습니다.

### 2. 가벼운 기동 ➡️ 검증 후 정상 한도 상향 (Dynamic Resource Scaling)
* 기동 단계: Green 컨테이너를 `384MB 메모리 / 0.55 CPU`라는 극한의 슬림 한도로 기동하여 DB나 기존 Blue에 영향을 주지 않도록 합니다.
* 전환 완료 후: 이전 Blue가 멈추고 램이 확보되면 Green의 cgroup 한도를 정상 운영치인 `448MB / 1.2 CPU`로 상향 조정합니다.

### 3. 무중단 Nginx Upstream의 원자적 심볼릭 교체
Nginx 설정 파일을 직접 수정하는 대신, 런타임 upstream 디렉터리의 심볼릭 링크(`current` -> `generation-xxx`)를 원자적으로 교체한 뒤 `nginx -s reload`를 호출합니다. 연결이 끊기지 않고 0밀리초 단위로 트래픽이 새 슬롯으로 넘어갑니다.

### 4. SSE(Server-Sent Events)를 위한 70초 커넥션 드레인 (Connection Draining)
온마루는 AI 여정 추천 진행 상황을 SSE 스트리밍으로 전달합니다. 트래픽을 Green으로 돌리자마자 Blue를 바로 죽여버리면 진행 중이던 사용자의 SSE 연결이 끊어집니다. 
따라서 Nginx 전환 후 **최대 연결 시간보다 긴 70초 동안 기존 연결이 안전하게 종료될 때까지 대기(Drain)**한 뒤 구 버전을 안전하게 내립니다.

---

## 실제 운영 검증 결과 (2026-10-04 실서버 리허설 측정치)

실제 Lightsail 운영 인스턴스에서 진행한 배포 리허설 측정 데이터입니다:

* **Green 기동 및 Healthy 도달 시간**: 약 **30초**
* **기동 시 메모리 점유**: 약 **212MB**
* **최소 가용 메모리(`MemAvailable`)**: **156MB 유지** (128MB 하한선 안전 통과)
* **스왑(Swap) 일시 증가량**: **약 114MB** (192MB 캡 미만 안전 통과)
* **기존 Blue의 응답 성공률**: **HTTP 200 (100%), 내부 레이턴시 21~37ms 유지**
* **OOM-Killed 발생 횟수**: **0건**

---

## 결론: 제약 조건이 낳은 단단한 엔지니어링

많은 돈을 들여 인프라를 무제한으로 늘리는 것은 쉽습니다. 하지만 **"월 $7 단일 인스턴스"라는 가혹한 예산과 물리적 제약** 속에서 OOM 한계와 스레드 고갈 문제를 하나씩 수학적으로 통제하며 완성한 이 Blue-Green 파이프라인은 우리 팀의 가장 자랑스러운 엔지니어링 자산 중 하나입니다.

그리고 이렇게 애써 지켜낸 1GB 메모리 환경이 악의적인 광클이나 외부 디도스 공격으로 무너지지 않도록, 오늘 우리는 그 가장 앞단에 **Cloudflare WAF**라는 최종 보호막을 씌워 온마루의 인프라 방어 체계를 완성했습니다.
