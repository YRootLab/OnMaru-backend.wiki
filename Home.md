# 🏮 OnMaru Backend Engineering Wiki

온마루(OnMaru) 백엔드 시스템의 아키텍처 의사결정, 보안 경계, 핵심 구현 스토리 및 기술 트러블슈팅을 기록하는 엔지니어링 위키입니다.

---

## 📚 Categories

### 🛡️ Security (보안 아키텍처)
서비스의 신뢰성과 데이터 무결성을 보장하기 위한 보안 계층 설계와 인프라 방어선 구축 기록입니다.
* [[Cloudflare WAF & Rate Limiting 도입기: 초당 수십 번의 광클과 DDoS를 에지에서 막아낸 여정|Security-Cloudflare-WAF-Rate-Limiting]]
* *Opaque Server Session & Guest Grant 격리 설계 (준비 중)*
* *CsrfProtectionFilter & Same-Origin Defense (준비 중)*

### ⚙️ Tech (기술 & 인프라)
모듈형 모놀리스 설계 원칙, 데이터 파이프라인, 그리고 멀티 런타임(Spring Boot & FastAPI) 오케스트레이션 기록입니다.
* *Spring Boot ↔ FastAPI 내부 서비스 토큰(HS256 JWT) 서명 및 통신 (준비 중)*
* *Neon PostgreSQL 브랜칭과 Flyway 무중단 마이그레이션 전략 (준비 중)*
* *Grafana Cloud 기반 분산 트레이싱 및 Telemetry PII Redaction (준비 중)*

### 🚀 Feature (도메인 기능 구현)
한옥·동네 탐색, AI 기반 여정 추천, 오디오 도슨트 등 온마루 핵심 기능의 구현 및 성능 최적화 스토리입니다.
* *AI 여정 생성 런타임 라이프사이클과 SSE 실시간 스트리밍 (준비 중)*
* *ODII 한국관광공사 오디오 도슨트 데이터 동기화 및 캐싱 (준비 중)*
* *방문 리뷰 등록의 멱등성(Idempotency) 보장과 소유권 은닉 (준비 중)*

---

> 💡 **Tip**: 오른쪽 사이드바(`Sidebar`)를 이용하시면 각 카테고리의 세부 문서를 빠르게 탐색하실 수 있습니다.
