# FreeLine 공개 전 민감정보 점검

## 결론

포트폴리오 공개 전 실제 화면 캡처와 문구에서 토큰, 엔트리 코드, QR payload, 관리자 계정, 서버 IP, secret이 노출되지 않도록 점검해야 한다. 이 문서는 코드 분석 기반의 민감정보 후보와 공개 시 주의할 표현을 정리한다.

## 공개하면 안 되는 정보

- JWT access token / refresh token
- Redis refresh token key, blacklist token
- 방문자 엔트리 코드
- 부스 관리자 loginId, 초기 rawPassword, 이메일
- 행사 운영자 이메일
- FCM token, Firebase service account
- QR payload 전체 문자열, 특히 활성 `qrKey`
- Cloudflare endpoint/access key/secret key/bucket
- DB username/password, Redis password, RabbitMQ username/password
- Jenkins, Grafana, Prometheus 등 운영 계정
- 내부 서버 IP, 사설 배포 host
- 실제 행사장 보안상 민감한 지도

## 코드상 민감정보 관련 위치

- 인증/토큰: `AuthService`, `JwtProvider`, `JwtAuthenticationFilter`
- 부스 관리자 계정 발급: `AuthService`, `BoothService.uploadBoothsByCsv`
- QR payload: `QrService`, `QrCodeUtil`
- FCM token: `PushNotificationService`, `FcmToken`
- 외부 저장소: `CloudflareConfig`, `CloudflareStorageUtil`
- 환경변수: `application.yml`, `infra/backend/docker-compose.yml`
- 서버 라우팅: `infra/nginx/conf.d/default.conf`, `infra/hosts.conf`

## 화면 캡처 시 마스킹 체크리스트

- 방문자 앱
  - 엔트리 코드 입력값 가림
  - 내 이름/visitor 정보 가림
  - QR 스캔 결과에 QR payload가 보이면 가림
  - 푸시 알림에 실제 부스명 공개 가능 여부 확인
- 부스 운영자 웹
  - 관리자 이름, loginId, 이메일 가림
  - QR code가 실제 활성 QR이면 더미 QR로 대체
  - 방문자 이름이 보이면 샘플 이름으로 대체
- 행사 운영자 웹
  - 부스 관리자 계정 modal의 rawPassword 가림
  - 엔트리 코드 목록 가림
  - 실제 이메일, 전화번호, 회사명 가림
  - 지도 이미지 공개 가능 여부 확인
- Swagger/API 문서
  - Authorization header 가림
  - request/response의 token, entryCode, qrCode 가림
  - 내부 host와 IP 가림

## 공개 문구 점검

### 안전한 표현

- "Redis를 QR 중복 스캔 방어와 SSE pub/sub에 사용했습니다."
- "대기 상태 변경 이벤트를 RabbitMQ로 발행하고 SSE/FCM 소비자로 분기했습니다."
- "QR은 호출된 방문자의 도착 확인 단계에 사용했습니다."
- "대기 순번 동시성은 추가 보완 후보로 분석했습니다."

### 조심해야 할 표현

- "Redis 기반 대기열": 대기열 원장은 PostgreSQL이다.
- "WebSocket 실시간 처리": 코드상 SSE가 확인된다.
- "READY 상태": 실제 상태명은 `REGISTERED`다.
- "CANCELLED": 실제 상태명은 `CANCELED`다.
- "완전한 동시성 보장": 대기 등록 순번의 명시적 lock은 확인되지 않는다.
- "AI 자동 지도 매핑 완성": AI Vision은 draft 생성 구조로 보이며 수동 매핑이 함께 있다.

## TODO

- TODO_USER_ROLE: 실제 본인 담당 영역만 포트폴리오에 반영
- TODO_FREELINE_PERIOD: 개발 기간 확인
- TODO_TEAM_SIZE: 팀 규모 확인
- TODO_GITHUB_URL: 공개 가능한 저장소 URL 확인
- TODO_DEMO_URL: 공개 가능한 시연 URL 확인
- TODO_METRIC: 성능/부하/운영 수치 확인
- TODO_SCREENSHOT_MASKING: 캡처 이미지 마스킹 확인
