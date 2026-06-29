# 포트폴리오 기여 후보 정리

## 1. 사용자 제공 또는 기억 기반 담당 후보

사용자 본인의 실제 담당 영역은 코드만으로 확인되지 않는다. 아래는 포트폴리오에 넣기 전에 본인이 담당 여부를 확인해야 하는 후보 목록이다.

- TODO_USER_ROLE: 대기열 API 설계/구현 담당 여부
- TODO_USER_ROLE: QR 도착 확인 기능 담당 여부
- TODO_USER_ROLE: 부스 운영자 SSE 대시보드 담당 여부
- TODO_USER_ROLE: FCM 알림 또는 RabbitMQ 이벤트 처리 담당 여부
- TODO_USER_ROLE: 부스 지도/혼잡도/예상 대기 시간 담당 여부
- TODO_USER_ROLE: 인프라, CI/CD, 모니터링 담당 여부
- TODO_USER_ROLE: 테스트 코드 작성 담당 여부

## 2. 코드상 확인 가능한 구현 영역

### 대기열 API 설계
- 구현 내용: 대기 등록, 호출, 취소, 미루기, 입장, 퇴장, 내 대기 목록, 예상 대기 시간 API가 분리되어 있다.
- 사용 기술: Spring Boot, Spring MVC, Spring Data JPA, Transaction
- 코드 근거: `WaitingController`, `WaitingService`, `BoothWaitingRepository`
- 포트폴리오 문장 예시: "대기 등록부터 호출, QR 도착 확인, 입장, 퇴장까지의 상태 전이를 API 단위로 분리하고 각 단계별 검증 로직을 구현했습니다."
- 면접 질문: "대기 상태가 잘못된 순서로 바뀌는 것을 어떻게 막았나요?"
- 과장 금지 표현: "모든 대기열 동시성을 완벽히 보장했다."

### 부스별 대기 등록/취소/호출/입장 처리
- 구현 내용: 부스별 대기 등록과 운영자 호출, 관리자 취소, 입장 처리를 지원한다.
- 사용 기술: JPA Repository, `@Transactional`, 도메인 enum
- 코드 근거: `WaitingService.createWaiting`, `callNextWaiting`, `cancelWaitingByAdmin`, `admitWaiting`
- 포트폴리오 문장 예시: "부스별 운영 정책을 반영해 호출 가능 인원과 호출 유효 시간을 계산하고, 대기 상태별 허용 작업을 분리했습니다."
- 면접 질문: "왜 `CALLED`에서 바로 `ENTERED`가 아니라 `REGISTERED`를 거치나요?"
- 과장 금지 표현: "현장 운영 정책을 모두 자동화했다."

### QR 기반 도착 확인
- 구현 내용: 부스 QR을 생성·재발급하고, 호출된 방문자가 QR을 스캔하면 `REGISTERED` 상태로 전환한다.
- 사용 기술: Redis lock, PostgreSQL QR 엔티티, 자체 payload parser
- 코드 근거: `QrService`, `QrCodeUtil`, `BoothQr`, `QrServiceTest`
- 포트폴리오 문장 예시: "QR payload의 prefix/purpose/version/key를 서버에서 검증하고, Redis scan lock으로 중복 스캔 요청을 방어했습니다."
- 면접 질문: "QR 위변조나 재사용은 어떻게 막았나요?"
- 과장 금지 표현: "암호학적으로 서명된 QR을 구현했다." 서명/HMAC은 코드상 확인되지 않는다.

### 실시간 대기열 상태 전달
- 구현 내용: 대기 상태 변경 이벤트를 RabbitMQ로 발행하고 SSE 소비자가 부스 운영자 화면 갱신 이벤트로 변환한다.
- 사용 기술: RabbitMQ, SSE, Redis pub/sub, Spring ApplicationEvent
- 코드 근거: `WaitingEventDispatcher`, `WaitingEventPublisher`, `BoothManagerWaitingEventConsumer`, `BoothManagerSseService`
- 포트폴리오 문장 예시: "대기 상태 변경을 도메인 이벤트로 분리하고 RabbitMQ 소비자를 통해 부스 운영자 SSE 화면 갱신과 FCM 알림으로 확장했습니다."
- 면접 질문: "왜 WebSocket이 아니라 SSE를 사용했나요?"
- 과장 금지 표현: "양방향 실시간 통신을 구현했다." SSE는 단방향이다.

### Redis 기반 락/인증/pub-sub
- 구현 내용: Redis는 refresh token, logout blacklist, 이메일 인증 상태, QR scan lock, QR 재발급 cooldown, SSE pub/sub에 사용된다.
- 사용 기술: Spring Data Redis, `StringRedisTemplate`
- 코드 근거: `AuthService`, `JwtAuthenticationFilter`, `QrService`, `BoothManagerSseService`, `BoothManagerRedisConfig`
- 포트폴리오 문장 예시: "Redis를 대기열 원장이 아니라 인증 상태, QR 중복 요청 방어, SSE 멀티 인스턴스 브로드캐스트에 목적별로 분리해 사용했습니다."
- 면접 질문: "Redis를 대기열 자체에 사용하지 않은 이유는 무엇인가요?"
- 과장 금지 표현: "Redis 기반 대기열 시스템." 대기열 저장은 DB 중심이다.

### FCM 기반 알림
- 구현 내용: 방문자 FCM 토큰을 저장하고 호출/만료/퇴장 리마인더 알림을 발송한다.
- 사용 기술: Firebase Admin SDK, RabbitMQ delayed queue
- 코드 근거: `PushNotificationService`, `WaitingFcmEventConsumer`, `WaitingFcmDelayPublisher`, `FcmToken`
- 포트폴리오 문장 예시: "호출 이벤트를 FCM 알림과 QR 체크 리마인더로 분기해 방문자가 앞큐 호출을 놓치지 않도록 설계했습니다."
- 면접 질문: "토큰이 없거나 FCM 설정이 없는 경우 어떻게 처리하나요?"
- 과장 금지 표현: "모든 사용자에게 실시간 푸시를 보장했다." 토큰 없음/설정 없음 분기 존재.

### 혼잡도 및 예상 대기 시간
- 구현 내용: 부스별 대기 인원과 체류 시간 정책으로 예상 대기 시간을 계산한다. 방문자 화면은 대기 인원 기반 혼잡도 표시를 한다.
- 사용 기술: JPA count query, 정책 resolver, React Native UI
- 코드 근거: `WaitingService.getExpectedWaitingTime`, `BoothMapService.calculateEstimatedWaitTime`, `fe/freeline-user/src/utils/booth-congestion.ts`
- 포트폴리오 문장 예시: "부스별 활성 대기 수와 체류 시간 정책을 이용해 예상 대기 시간을 계산하고 지도 화면에 대기 인원 기반 혼잡도를 표시했습니다."
- 면접 질문: "예상 대기 시간 계산식의 한계는 무엇인가요?"
- 과장 금지 표현: "정확한 대기 시간을 예측했다." 정책 기반 추정이다.

### 행사장 지도/부스 위치 데이터 관리
- 구현 내용: 지도 이미지와 부스 영역을 비율 좌표로 저장하고, AI Vision 분석 결과를 draft로 활용한다.
- 사용 기술: Multipart upload, Cloudflare R2, AI Vision HTTP client, JSON snapshot
- 코드 근거: `BoothMapService`, `EventMap`, `BoothMapArea`, `AiVisionClient`, `MapAreaEditor`
- 포트폴리오 문장 예시: "지도 이미지 위 부스 좌표를 비율 기반으로 저장해 화면 크기 변화에도 같은 영역을 표시할 수 있도록 구현했습니다."
- 면접 질문: "좌표를 픽셀이 아니라 비율로 저장한 이유는 무엇인가요?"
- 과장 금지 표현: "AI가 부스 매핑을 완전히 자동화했다." draft 생성과 수동 매핑 구조다.

### 관리자 권한 분리
- 구현 내용: 행사 운영자와 부스 운영자의 접근 범위를 분리한다.
- 사용 기술: Spring Security, JWT, `@PreAuthorize`, custom access service
- 코드 근거: `Role`, `SecurityConfig`, `BoothAccessService`, `EventService.validateEventOwnership`
- 포트폴리오 문장 예시: "행사 운영자는 본인 행사 범위, 부스 운영자는 본인 부스 범위로 접근을 제한하는 권한 검증 레이어를 구성했습니다."
- 면접 질문: "URL은 permitAll인데 권한은 어디서 검증되나요?"
- 과장 금지 표현: "모든 API가 URL 레벨에서 완전하게 차단된다." 일부는 method/service 레벨 검증이다.

### 예외 처리와 테스트
- 구현 내용: 도메인별 예외 코드와 테스트가 존재한다. 대기열, QR, SSE/FCM 이벤트 흐름 테스트가 확인된다.
- 사용 기술: JUnit, Mockito, AssertJ, Testcontainers
- 코드 근거: `ErrorCode`, `GlobalExceptionHandler`, `WaitingServiceTest`, `QrServiceTest`, `WaitingRabbitMqFlowTest`
- 포트폴리오 문장 예시: "상태 전이와 QR 만료, 이벤트 분기처럼 장애 가능성이 큰 흐름을 단위 테스트로 검증했습니다."
- 면접 질문: "어떤 케이스를 테스트 우선순위로 잡았나요?"
- 과장 금지 표현: "E2E 전체를 완전 자동화했다." E2E 스크립트는 있으나 실제 실행 결과는 확인 필요.

### 배포/인프라
- 구현 내용: PostgreSQL, Redis, RabbitMQ, backend, frontend, monitoring, Hadoop 계층의 Docker Compose와 Jenkins/Nginx 설정이 있다.
- 사용 기술: Docker Compose, Jenkins, Nginx, Prometheus, Grafana, Hadoop, Hive, Flume, k6
- 코드 근거: `infra/*/docker-compose.yml`, `infra/Jenkinsfile`, `infra/nginx/conf.d/default.conf.template`, `infra/loadtest`
- 포트폴리오 문장 예시: "서비스 구성 요소를 Docker Compose로 분리하고 Nginx reverse proxy와 Prometheus/Grafana 모니터링 구성을 마련했습니다."
- 면접 질문: "배포에서 각 컴포넌트의 의존성은 어떻게 관리했나요?"
- 과장 금지 표현: "무중단 배포를 구현했다." 무중단 전략은 코드상 확인 필요.

## 3. 팀 프로젝트 전체 기능으로 보이는 영역

- 방문자 앱 전체 UI/UX
- 부스 운영자 웹 전체 UI/UX
- 행사 운영자 웹 전체 UI/UX
- Hadoop/Hive/Flume 리포트 파이프라인
- Jenkins/Nginx/Monitoring 전체 배포 구성
- Cloudflare R2 파일 업로드
- AI Vision 지도 분석 서버

위 항목은 저장소에 구현 흔적은 있으나, 사용자의 개인 담당 여부는 확인되지 않는다.

## 4. 추가 확인이 필요한 영역

- 실제 팀 구성, 개발 기간, 개인 담당 범위
- GitHub URL, 배포 URL, 시연 URL
- 성능 수치, 부하 테스트 결과, 운영 지표
- 실제 현장 적용 여부
- 보안 민감정보 마스킹 완료 여부
- 행사 운영 대시보드의 임시 집계값 교체 여부
- 대기 등록 순번 동시성 보완 여부
