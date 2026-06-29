# FreeLine 포트폴리오 시각 자료 준비 목록

권장 경로:

- `public/assets/freeline/screenshots/`
- `public/assets/freeline/diagrams/`
- `public/assets/freeline/demo/`

## 서비스 대표 화면

- 왜 필요한지: 프로젝트 카드와 상세 페이지 첫 화면에서 서비스 정체성을 보여준다.
- 캡처 추천: 방문자 앱 홈 화면 또는 행사 지도와 대기 현황이 함께 보이는 화면
- 공개하면 안 되는 정보: 실제 방문자 이름, 엔트리 코드, access token, 내부 URL
- 추천 파일명: `public/assets/freeline/screenshots/freeline-main.png`
- alt text: "FreeLine 방문자 앱 홈에서 행사 정보와 현재 대기 현황을 보여주는 화면"

## 방문자 대기 등록 화면

- 왜 필요한지: 핵심 사용자 흐름인 부스 대기 등록을 보여준다.
- 캡처 추천: 부스 상세 화면의 현재 대기 인원, 예상 대기 시간, 예약 버튼
- 공개하면 안 되는 정보: 실제 부스 운영자 개인정보, 내부 API 주소
- 추천 파일명: `public/assets/freeline/screenshots/visitor-waiting-register.png`
- alt text: "방문자가 부스 상세 화면에서 대기 인원과 예상 시간을 확인하고 대기를 등록하는 화면"

## 부스 지도 / 행사장 지도 화면

- 왜 필요한지: FreeLine이 단순 목록형 대기 앱이 아니라 현장 동선과 부스 위치를 함께 다루는 서비스임을 보여준다.
- 캡처 추천: 지도 이미지 위 부스 영역 overlay, 부스 선택 bottom sheet
- 공개하면 안 되는 정보: 실제 행사장 내부 보안 정보가 담긴 지도
- 추천 파일명: `public/assets/freeline/screenshots/event-map.png`
- alt text: "행사장 지도 위에 부스 위치와 대기 현황이 표시된 FreeLine 지도 화면"

## 부스별 혼잡도 화면

- 왜 필요한지: 대기 인원 기반 혼잡도 표시 기능을 설명할 수 있다.
- 캡처 추천: 부스 목록 또는 지도에서 혼잡도 badge가 보이는 화면
- 공개하면 안 되는 정보: 실제 운영 중 부스명, 민감한 현장 데이터
- 추천 파일명: `public/assets/freeline/screenshots/booth-congestion.png`
- alt text: "부스별 대기 인원과 혼잡도가 표시된 화면"

## 내 대기 현황 화면

- 왜 필요한지: 방문자가 여러 부스 대기를 관리하는 흐름을 보여준다.
- 캡처 추천: 내 예약/대기 목록 화면, `WAITING`, `CALLED` 상태 카드
- 공개하면 안 되는 정보: visitorId, 실제 이름, 엔트리 코드
- 추천 파일명: `public/assets/freeline/screenshots/my-waitings.png`
- alt text: "방문자가 현재 등록한 부스 대기 목록과 순번을 확인하는 화면"

## 호출 알림 화면

- 왜 필요한지: FCM과 호출 후 QR 체크 흐름을 시각화한다.
- 캡처 추천: 앱 푸시 알림, 호출 상태 대기 카드, QR 스캔 버튼
- 공개하면 안 되는 정보: FCM token, 개인 식별 정보
- 추천 파일명: `public/assets/freeline/screenshots/call-notification.png`
- alt text: "부스 호출 알림을 받고 QR 스캔을 안내받는 방문자 앱 화면"

## 부스 운영자 대기열 관리 화면

- 왜 필요한지: 부스 운영자의 핵심 기능인 호출/입장/취소 처리를 보여준다.
- 캡처 추천: 앞큐, 이용 중 목록, 호출 버튼, 입장 처리 버튼, SSE로 갱신되는 대기 카드
- 공개하면 안 되는 정보: 운영자 계정, 실제 이메일, 비밀번호
- 추천 파일명: `public/assets/freeline/screenshots/booth-manager-queue.png`
- alt text: "부스 운영자가 대기자를 호출하고 입장 처리하는 대기열 관리 화면"

## 행사 운영자 부스 관리 화면

- 왜 필요한지: 행사 운영자가 부스와 계정을 관리하는 admin 기능을 보여준다.
- 캡처 추천: 부스 목록, CSV 등록, 부스 정책 설정, 부스 관리자 계정 관리
- 공개하면 안 되는 정보: 관리자 이메일, 초기 비밀번호, 내부 계정
- 추천 파일명: `public/assets/freeline/screenshots/event-admin-booths.png`
- alt text: "행사 운영자가 행사 부스와 부스 관리자 계정을 관리하는 화면"

## QR 스캔 또는 QR 체크인 화면

- 왜 필요한지: `CALLED → REGISTERED` 상태 전이의 핵심 증거 자료다.
- 캡처 추천: QR 스캔 화면, 스캔 성공 화면, 부스 운영자 QR 표시 화면
- 공개하면 안 되는 정보: 실제 활성 QR key, 재사용 가능한 QR payload
- 추천 파일명: `public/assets/freeline/screenshots/qr-checkin.png`
- alt text: "호출된 방문자가 부스 QR을 스캔해 도착 확인하는 화면"

## 전체 시스템 아키텍처 다이어그램

- 왜 필요한지: 백엔드 포트폴리오에서 기술 구조를 빠르게 설명할 수 있다.
- 캡처/제작 추천: 방문자 앱, 부스 웹, 행사 웹, Spring Boot, PostgreSQL, Redis, RabbitMQ, FCM, SSE, Nginx를 연결한 구조도
- 공개하면 안 되는 정보: 서버 IP, 실제 secret, 사설 도메인
- 추천 파일명: `public/assets/freeline/diagrams/system-architecture.png`
- alt text: "FreeLine 프론트엔드, 백엔드, 데이터베이스, Redis, RabbitMQ, SSE, FCM 연결 구조도"

## 대기열 상태 전이 다이어그램

- 왜 필요한지: 면접에서 상태 전이 설계를 설명하기 쉽다.
- 캡처/제작 추천: `WAITING → CALLED → REGISTERED → ENTERED → EXITED`, 예외 `EXPIRED`, `CANCELED`
- 공개하면 안 되는 정보: 없음
- 추천 파일명: `public/assets/freeline/diagrams/waiting-state-flow.png`
- alt text: "FreeLine 대기열 상태 전이 다이어그램"

## 실시간 알림 구조도

- 왜 필요한지: RabbitMQ, SSE, FCM, Redis pub/sub의 역할 분리를 보여준다.
- 캡처/제작 추천: WaitingService → ApplicationEvent → RabbitMQ → SSE Consumer/FCM Consumer/Expire Scheduler → Redis/SSE/FCM 흐름
- 공개하면 안 되는 정보: RabbitMQ 계정, queue 운영 주소
- 추천 파일명: `public/assets/freeline/diagrams/realtime-notification-flow.png`
- alt text: "대기 상태 변경 이벤트가 RabbitMQ를 거쳐 SSE와 FCM으로 전달되는 구조도"

## ERD

- 왜 필요한지: 도메인 모델의 규모와 관계를 보여준다.
- 캡처/제작 추천: events, event_policies, booths, booth_policies, visitors, booth_waiting, booth_qr, fcm_token, event_maps, booth_map_areas 중심
- 공개하면 안 되는 정보: 실제 운영 DB 값
- 추천 파일명: `public/assets/freeline/diagrams/erd-core.png`
- alt text: "FreeLine 행사, 부스, 방문자, 대기열, QR, 지도 테이블 중심 ERD"

## API 문서 캡처

- 왜 필요한지: Springdoc 기반 API 문서화 근거로 쓸 수 있다.
- 캡처 추천: Swagger UI의 Waiting, QR, BoothManager API 그룹
- 공개하면 안 되는 정보: 인증 토큰, 실제 request body의 개인정보
- 추천 파일명: `public/assets/freeline/screenshots/swagger-waiting-api.png`
- alt text: "FreeLine Swagger UI에 정리된 대기열 API 문서 화면"

## Redis/SSE/FCM 구조 설명 이미지

- 왜 필요한지: 실시간 처리 구조를 포트폴리오 카드 또는 상세 섹션에서 강조할 수 있다.
- 제작 추천: Redis 사용 목적을 인증, QR lock, SSE pub/sub로 분리한 그림
- 공개하면 안 되는 정보: Redis password, FCM service account, Firebase project id
- 추천 파일명: `public/assets/freeline/diagrams/redis-sse-fcm.png`
- alt text: "Redis, SSE, FCM이 FreeLine 대기열 알림 구조에서 맡는 역할을 설명한 다이어그램"

## Demo GIF 또는 짧은 영상

- 왜 필요한지: 대기 등록 → 호출 → QR 스캔 → 입장 흐름을 한 번에 보여준다.
- 제작 추천: 20~40초 길이로 방문자 앱과 부스 운영자 화면을 나란히 보여주는 녹화
- 공개하면 안 되는 정보: 실제 토큰, 계정, 엔트리 코드, 내부 서버 주소
- 추천 파일명: `public/assets/freeline/demo/waiting-flow-demo.gif`
- alt text: "방문자 대기 등록부터 부스 운영자 호출과 QR 도착 확인까지 이어지는 FreeLine 데모"
