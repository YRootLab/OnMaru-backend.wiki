# Neon Serverless DB에서 AWS Lightsail 자체 PostgreSQL로 갈아탄 이유

> **작성일**: 2026-11-09  
> **카테고리**: `Tech` / `Database`  
> **관련 이슈**: Issue #519, PR #531  
> **태그**: `PostgreSQL`, `Neon`, `AWS-Lightsail`, `PostGIS`, `TourAPI`, `Flyway`

---

## 들어가며: Serverless DB의 매력과 온마루의 현실

프로젝트 초기에는 인프라 관리 부담을 줄이고 빠른 프로토타이핑을 위해 **Neon(Serverless PostgreSQL)**을 도입했습니다. 브랜칭 기능으로 개발/테스트 DB를 손쉽게 복제할 수 있고, 사용하지 않을 때는 컴퓨팅이 0으로 스케일다운된다는 점은 매력적인 선택지처럼 보였습니다.

하지만 온마루의 핵심 도메인이 구체화되고, 한국관광공사의 대규모 TourAPI 데이터와 Odii 오디오 가이드 데이터를 실제 적재·동기화하기 시작하면서 **"서버리스 DB를 엔터프라이즈 백엔드의 프로덕션 원본으로 삼기에는 해결하기 힘든 물리적 한계들"**이 속속 드러나기 시작했습니다.

결국 우리는 운영 안정성을 위해 Neon을 완전히 떼어내고, **AWS Lightsail 인스턴스 내부의 격리된 Docker 컨테이너 환경(PostgreSQL 17 + PostGIS 3.5)**으로 원본 DB를 전면 이전(Cutover)하기로 결정했습니다. 이 글에서는 그 과정에서 겪었던 기술적 한계와 이전 결정을 공유합니다.

---

## 왜 Neon에서 탈출해야 했을까? (직면했던 4가지 문제)

```mermaid
graph TD
    subgraph Neon_Issues["Neon Serverless 환경의 한계"]
        Cold["1. Cold Start & 연결 타임아웃<br/>(Spring startup 시 Flyway 실패)"]
        Spatial["2. 대규모 PostGIS 공간 쿼리 성능 편차<br/>(지도 뷰포트 100+ item 조회 지연)"]
        Bulk["3. TourAPI 대용량 벌크 적재 병목<br/>(수만 건 데이터 동기화 시 레이턴시 급증)"]
        NetIsolation["4. 완전한 사설망(Private VPC) 격리 부재<br/>(퍼블릭 엔드포인트 의존)"]
    end

    subgraph Solution["AWS Lightsail 컨테이너 이전"]
        LocalPG["Docker 내부 네트워크 직결<br/>(Spring 8080 ↔ PG 5432)"]
        StableEngine["상시 상주 메모리 & PostGIS 17 전용 튜닝"]
        ZeroHop["Zero-Hop 로컬 I/O & 안정적인 배치 적재"]
    end

    Cold -.-> LocalPG
    Spatial -.-> StableEngine
    Bulk -.-> ZeroHop
    NetIsolation -.-> LocalPG
```

### 1. Spring Boot Startup과 Flyway 마이그레이션에서의 Cold Start 불안정
온마루는 애플리케이션 시작 시점에 Flyway를 통해 baseline 스키마와 롤 권한 분리(`onmaru_migration`, `onmaru_runtime`)를 검증합니다. 그런데 서버리스 DB 특성상 유휴 상태에서 깨어나는 **Cold Start(슬립 해제) 지연** 때문에 커넥션 풀(HikariCP) 타임아웃이 발생하거나 마이그레이션 도중 락 경합이 생기는 문제가 빈번했습니다. 서버 기동이 즉각적이고 결정론적(Deterministic)이어야 하는 CI/CD 환경에서 이는 치명적인 결함이었습니다.

### 2. 대규모 TourAPI / Odii 데이터 적재 및 공간 쿼리(PostGIS) I/O 병목
온마루는 전국 수만 건의 문화관광 데이터와 오디오 도슨트를 수집하고, 사용자의 현재 위경도 반경 내 한옥과 명소를 고속으로 검색해야 합니다. 
* 공간 인덱스(GIST)를 활용한 반경 탐색(`ST_DWithin`)과 폴리곤 경계 조회가 잦은데, Neon의 컴퓨팅-스토리지 분리 아키텍처는 원격 스토리지 페이징 I/O 때문에 로컬 디스크 대비 레이턴시 편차가 컸습니다.
* TourAPI 증분 동기화 배치 시 수천~수만 건의 row를 upsert할 때 발생하는 지연 시간 역시 상시 가동형 로컬 PostgreSQL에 비해 현저히 불리했습니다.

### 3. DB 포트 외부 노출과 네트워크 보안 격리
Neon은 클라우드 기반 서비스이므로 결국 인터넷 공용 엔드포인트를 통해 접근해야 합니다. 아무리 SSL과 인증 토큰을 쓴다 해도, 원본 데이터베이스 포트가 공용 네트워크 상에 노출되어 있다는 점은 늘 보안적 찜찜함으로 남았습니다. 

### 4. 비용과 리소스 제어의 불확실성
서버리스는 쿼리가 늘어나고 데이터 적재량이 커질수록 컴퓨팅 유닛(CU) 사용량과 스토리지 비용을 사전에 예측하기 어렵습니다. 반면 단일 인스턴스에 DB를 직접 올리면 월 고정 비용 안에서 메모리와 디스크 I/O를 우리가 100% 통제할 수 있습니다.

---

## 해결: AWS Lightsail 내부 Docker 사설 네트워크로의 이전

우리는 Issue #519를 통해 Neon의 데이터를 덤프받아 **AWS Lightsail 단일 호스트 내부의 Docker Compose 환경**으로 이전했습니다.

```text
[외부 인터넷]
   │
   ▼ (80, 443만 개방)
[Nginx Container]
   │ (Docker 내부 bridge network)
   ▼
[Spring Boot Container (8080)]
   │ (완전 분리된 Docker 내부 DB 네트워크)
   ▼
[PostgreSQL 17 + PostGIS 3.5 Container (5432)]
   │
   └─ Named Volume (/var/lib/postgresql/data)
```

### 핵심 구현 포인트
1. **완벽한 포트 은닉 (Zero Public Exposure)**:
   * 호스트 방화벽에서 5432 포트는 아예 열지 않습니다.
   * PostgreSQL 컨테이너는 Nginx도 접근할 수 없도록 **오직 Spring Boot 컨테이너와만 공유하는 별도의 Docker 사설 내부 네트워크**에 격리했습니다.
2. **역할(Role) 기반 권한 분리 원칙 유지**:
   * bootstrap 슈퍼유저로 앱을 연결하지 않고, `postgres/init/01-create-login-roles.sh` 스크립트를 통해 `onmaru_migration`(DDL 권한)과 `onmaru_runtime`(DML만 허용, DDL 원천 차단) 계정을 엄격히 분리했습니다.
3. **로컬 고속 I/O 확보**:
   * AWS Lightsail의 SSD Named Volume에 데이터를 올려 PostGIS 공간 쿼리와 TourAPI 적재 속도가 비약적으로 안정화되었습니다.

---

## 결론: 은탄환은 없다, 우리 워크로드에 맞는 인프라가 정답이다

Serverless DB는 트래픽이 불규칙하고 관리 포인트가 적은 가벼운 CRUD 앱에는 최고의 선택일 수 있습니다. 하지만 **PostGIS 공간 연산, 대량 공공데이터 동기화 배치, 엄격한 구동 타임아웃**이 요구되는 온마루의 워크로드에는 **"직접 컨테이너로 격리하여 상시 운영하는 PostgreSQL"**이 훨씬 안정적이고 경제적인 선택이었습니다.

우리는 이 결정을 통해 DB 레이턴시의 불확실성을 없애고, 온마루의 데이터 주권을 완전히 확보할 수 있었습니다.
