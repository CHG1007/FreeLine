# FreeLine 기술 스택 정리

## Backend

### Java 21 / Spring Boot 4
- 사용 근거 파일: `be/Freeline/build.gradle`
- 프로젝트에서 맡은 역할: REST API, 도메인 서비스, 트랜잭션, 이벤트 처리의 중심 런타임
- 설명 포인트: 대기열처럼 상태 전이가 많은 도메인을 서비스 단위 트랜잭션과 enum 상태로 관리했다.
- 면접 질문 후보: "Spring Boot 4를 사용하면서 Jakarta/Spring Security 설정에서 주의한 점은 무엇인가요?"
- 주의할 표현: Spring Boot 4 선택 이유가 팀 표준인지 개인 판단인지 확인 필요.

### Spring MVC / Validation
- 사용 근거 파일: `WaitingController`, `BoothController`, `EventController`, DTO의 validation annotation
- 프로젝트에서 맡은 역할: 방문자, 부스 운영자, 행사 운영자 API endpoint 제공
- 설명 포인트: 도메인별 controller를 분리하고 Swagger annotation으로 API 문서화를 지원했다.
- 면접 질문 후보: "Controller와 Service의 책임을 어떻게 나눴나요?"
- 주의할 표현: "완전한 REST 설계"처럼 과장하지 말 것.

### Spring Security / JWT
- 사용 근거 파일: `SecurityConfig`, `JwtAuthenticationFilter`, `JwtProvider`, `Role`
- 프로젝트에서 맡은 역할: `EVENT_ADMIN`, `BOOTH_ADMIN`, `VISITOR` 역할 기반 인증
- 설명 포인트: JWT subject를 사용자 id로 쓰고 role claim으로 권한을 판단한다. Redis blacklist로 logout token을 차단한다.
- 면접 질문 후보: "URL permitAll 설정과 method/service 권한 검증의 관계는 무엇인가요?"
- 주의할 표현: 일부 endpoint가 `permitAll`이며 권한 검증은 `@PreAuthorize`와 service validation에 의존한다.

### Spring Data JPA
- 사용 근거 파일: `BoothWaitingRepository`, `EventRepository`, `BoothRepository`, entity 패키지
- 프로젝트에서 맡은 역할: PostgreSQL 기반 도메인 영속성 처리
- 설명 포인트: waiting 상태별 count, exists, ordered query로 대기 순번과 화면 데이터를 계산한다.
- 면접 질문 후보: "대기 순번 조회가 많아질 때 어떤 인덱스가 필요한가요?"
- 주의할 표현: 명시적 pessimistic lock은 확인되지 않는다.

## Database

### PostgreSQL
- 사용 근거 파일: `infra/backend/docker-compose.yml`, `application.yml`, `ddl.sql`, `build.gradle`
- 프로젝트에서 맡은 역할: 행사, 부스, 방문자, 대기, QR, 지도, FCM 토큰, 리포트 결과 저장
- 설명 포인트: 대기열 원장은 Redis가 아니라 PostgreSQL `booth_waiting` 테이블에 저장된다.
- 면접 질문 후보: "대기열을 DB에 저장한 장단점은 무엇인가요?"
- 주의할 표현: "Redis queue로 대기열을 관리했다"는 표현 금지.

### DDL / Index
- 사용 근거 파일: `be/Freeline/src/main/resources/ddl.sql`
- 프로젝트에서 맡은 역할: 테이블, FK, unique index, 조회 index 정의
- 설명 포인트: `booth_waiting`, `booth_qr`, `fcm_token`, `event_maps`, `booth_map_areas` 등 핵심 테이블이 있다.
- 면접 질문 후보: "동일 부스 중복 대기 방지는 DB 제약과 애플리케이션 검증 중 어디에 있나요?"
- 주의할 표현: 대기 중복 방지 DB unique constraint는 코드상 확인되지 않는다.

## Cache / Queue / Realtime

### Redis
- 사용 근거 파일: `AuthService`, `QrService`, `BoothManagerSseService`, `BoothManagerRedisConfig`
- 프로젝트에서 맡은 역할: 인증 상태, QR lock/cooldown, SSE pub/sub
- 설명 포인트: 목적별 Redis 사용을 구분해 설명한다.
  - 인증: 이메일 코드, 이메일 인증 완료 상태, refresh token, logout blacklist
  - QR: scan lock, reissue cooldown
  - Realtime: 부스별 SSE 이벤트 Redis pub/sub
- 면접 질문 후보: "QR 스캔 락 TTL이 너무 짧거나 길면 어떤 문제가 생기나요?"
- 주의할 표현: Redis lock은 QR 스캔에 한정된다. 대기 등록 순번 lock으로 확인되지 않는다.

### RabbitMQ
- 사용 근거 파일: `RabbitMqConfig`, `WaitingEventPublisher`, `application.yml`, `infra/backend/docker-compose.yml`
- 프로젝트에서 맡은 역할: 대기 상태 변경 이벤트 분배, SSE/FCM/만료 예약 큐
- 설명 포인트: 하나의 대기 이벤트를 SSE와 FCM channel로 분리하고 retry/DLQ를 설정했다.
- 면접 질문 후보: "RabbitMQ를 사용한 이유와 실패 시 재처리는 어떻게 구성했나요?"
- 주의할 표현: 실제 운영 재처리 지표는 TODO_METRIC.

### SSE
- 사용 근거 파일: `BoothManagerSseService`, `BoothManagerController.subscribe`, `fe/freeline-booth/src/hooks/useWaitingSSE.ts`
- 프로젝트에서 맡은 역할: 부스 운영자 화면에 대기열 변경 이벤트 전달
- 설명 포인트: 서버에서 클라이언트로 단방향 이벤트를 전송하기에 호출/입장 상태 갱신에 적합하다.
- 면접 질문 후보: "SSE와 WebSocket 중 SSE를 선택할 수 있는 상황은 무엇인가요?"
- 주의할 표현: WebSocket은 코드상 확인되지 않는다.

## Notification

### Firebase Admin SDK / FCM
- 사용 근거 파일: `build.gradle`, `FirebaseConfig`, `PushNotificationService`, `WaitingFcmEventConsumer`
- 프로젝트에서 맡은 역할: 방문자 앱 호출/리마인더/만료/퇴장 알림
- 설명 포인트: FCM 토큰을 visitor/device 단위로 저장하고 상태 검증 후 발송한다.
- 면접 질문 후보: "FCM 토큰이 없거나 만료되면 어떻게 처리하나요?"
- 주의할 표현: 모든 방문자에게 알림 도달을 보장한다고 말하지 말 것.

## QR / Identity

### QR Payload
- 사용 근거 파일: `QrCodeUtil`, `QrService`, `QrPayloadDto`
- 프로젝트에서 맡은 역할: 부스 QR 발급과 호출 방문자 도착 확인
- 설명 포인트: payload는 `prefix|purpose|version|boothId|qrKey` 구조이고 DB의 활성 QR과 대조한다.
- 면접 질문 후보: "QR payload에 서명을 붙인다면 어떻게 확장하겠나요?"
- 주의할 표현: 현재 payload는 HMAC/JWS 서명 구조가 아니다.

### Entry Code
- 사용 근거 파일: `AuthService.createEntryCodesBulk`, `AuthService.visitorEnter`, `Visitor`
- 프로젝트에서 맡은 역할: 행사 방문자 인증 및 visitorId 발급
- 설명 포인트: 행사 운영자가 엔트리 코드를 발급하고 방문자는 코드로 인증한다.
- 면접 질문 후보: "entryCode 재사용은 어떻게 막나요?"
- 주의할 표현: "게스트 QR 기반 식별"은 코드상 확인되지 않는다.

## Frontend

### Expo React Native
- 사용 근거 파일: `fe/freeline-user/package.json`, `app/(tabs)`, `src/features/api`
- 프로젝트에서 맡은 역할: 방문자 모바일 앱
- 설명 포인트: QR 스캔, FCM 토큰 등록, 대기 현황, 부스 지도, 부스 상세를 제공한다.
- 면접 질문 후보: "모바일에서 대기 상태를 어떻게 갱신하나요?"
- 주의할 표현: 방문자 앱의 SSE 구독은 확인되지 않는다.

### Next.js 부스 운영자 웹
- 사용 근거 파일: `fe/freeline-booth/package.json`, `src/hooks/useWaitingSSE.ts`, `next.config.ts`
- 프로젝트에서 맡은 역할: 부스 운영자 대시보드와 QR/대기 관리
- 설명 포인트: SSE를 통해 대기열 변경을 실시간 반영한다.
- 면접 질문 후보: "SSE 재연결 처리는 프론트에서 어떻게 하나요?"
- 주의할 표현: 구현 세부는 hook 확인 후 말할 것.

### Next.js 행사 운영자 웹
- 사용 근거 파일: `fe/freeline-super/package.json`, `src/app/events`, `MapAreaEditor`
- 프로젝트에서 맡은 역할: 행사, 부스, 지도, 티켓, 리포트 관리
- 설명 포인트: 행사 운영자가 전체 운영 데이터를 관리하는 admin UI다.
- 면접 질문 후보: "지도 영역 편집 데이터를 어떤 구조로 API에 보냈나요?"
- 주의할 표현: 모든 화면이 완성됐다는 표현은 실제 시연 확인 필요.

## Infra / DevOps

### Docker Compose
- 사용 근거 파일: `infra/backend/docker-compose.yml`, `infra/frontend/docker-compose.yml`
- 프로젝트에서 맡은 역할: PostgreSQL, Redis, RabbitMQ, backend, frontend 계층 실행
- 설명 포인트: backend가 DB/Redis/RabbitMQ healthcheck 이후 시작되도록 depends_on이 구성되어 있다.
- 면접 질문 후보: "컨테이너 의존성과 healthcheck를 왜 설정했나요?"
- 주의할 표현: 실제 실행은 이번 분석에서 수행하지 않았다.

### Nginx
- 사용 근거 파일: `infra/nginx/conf.d/default.conf.template`
- 프로젝트에서 맡은 역할: backend, frontend, booth, super, swagger, monitoring reverse proxy
- 설명 포인트: 경로 기반으로 여러 서비스를 라우팅한다.
- 면접 질문 후보: "SSE proxy에서 timeout/header 설정이 필요할 수 있는데 어떻게 대응하나요?"
- 주의할 표현: 운영 튜닝 결과는 확인 필요.

### Jenkins
- 사용 근거 파일: `infra/Jenkinsfile`, `be/Freeline/Jenkinsfile`, `fe/Jenkinsfile`
- 프로젝트에서 맡은 역할: CI/CD 파이프라인 후보
- 설명 포인트: infra component별 배포 스크립트와 Jenkinsfile이 있다.
- 면접 질문 후보: "배포 순서는 왜 중요했나요?"
- 주의할 표현: 개인 담당 여부 확인 필요.

### Prometheus / Grafana / k6
- 사용 근거 파일: `application.yml` actuator 설정, `infra/monitoring`, `infra/loadtest`
- 프로젝트에서 맡은 역할: 모니터링과 부하 테스트 환경
- 설명 포인트: actuator prometheus endpoint와 Grafana dashboard provisioning이 있다.
- 면접 질문 후보: "어떤 지표를 모니터링했나요?"
- 주의할 표현: 실제 수치가 없으면 TODO_METRIC.

### Hadoop / Hive / Flume
- 사용 근거 파일: `infra/hadoop`, `infra/flume-agent`, `domain.report`
- 프로젝트에서 맡은 역할: 행동 로그 및 DB dump 기반 리포트 분석
- 설명 포인트: action log를 Flume/HDFS로 수집하고 Hive 분석 결과를 report table로 조회하는 구조가 있다.
- 면접 질문 후보: "실시간 대시보드와 배치 리포트의 차이는 무엇인가요?"
- 주의할 표현: 개인 담당 여부 확인 필요.

## Test / Documentation

### JUnit / Mockito / Testcontainers
- 사용 근거 파일: `build.gradle`, `src/test/java`
- 프로젝트에서 맡은 역할: 도메인 서비스, QR, 이벤트 흐름, repository 테스트
- 설명 포인트: 대기 상태 전이와 QR 만료 같은 핵심 경로를 테스트한다.
- 면접 질문 후보: "동시성 테스트는 어떤 식으로 보완할 수 있나요?"
- 주의할 표현: 이번 분석에서는 테스트를 실행하지 않았다.

### Springdoc OpenAPI
- 사용 근거 파일: `build.gradle`, `SwaggerConfig`, controller `@Operation`
- 프로젝트에서 맡은 역할: Swagger UI/API 문서화
- 설명 포인트: Controller 단위로 tag와 operation 설명을 작성했다.
- 면접 질문 후보: "API 문서와 실제 DTO 변경을 어떻게 동기화했나요?"
- 주의할 표현: API 문서 캡처는 별도 준비 필요.

## Collaboration

### README / LOCAL_DEV / Infra Docs
- 사용 근거 파일: `README.md`, `LOCAL_DEV.md`, `infra/README.md`
- 프로젝트에서 맡은 역할: 개발 환경, 실행 순서, 인프라 운영 설명
- 설명 포인트: 로컬 개발과 포팅 문서가 분리되어 있다.
- 면접 질문 후보: "신규 팀원이 환경을 띄울 때 어떤 문서를 봐야 하나요?"
- 주의할 표현: README는 구현 근거가 아니라 보조 설명으로만 사용한다.
