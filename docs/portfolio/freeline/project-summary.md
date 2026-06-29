# FreeLine 프로젝트 요약

## 한 줄 소개

FreeLine은 축제·박람회 현장에서 방문자가 모바일로 부스 대기열에 등록하고, 부스 운영자가 호출·입장·취소 상태를 실시간으로 관리할 수 있도록 만든 대기열 관리 플랫폼이다.

## 프로젝트 목적

- 현장 방문자가 물리적으로 줄을 서지 않고 모바일에서 부스 대기열에 등록하도록 한다.
- 부스 운영자가 현재 대기열, 앞큐, 입장 중 사용자를 구분해 처리하도록 한다.
- 행사 운영자가 행사, 부스, 부스별 정책, 지도 영역, 방문자 엔트리 코드를 관리하도록 한다.
- QR, SSE, FCM, RabbitMQ, Redis를 조합해 호출 이후 도착 확인과 운영자 화면 갱신을 지원한다.

## 해결하려는 현장 문제

- 인기 부스 앞에 긴 물리 대기줄이 생겨 행사장 동선과 운영 효율이 떨어지는 문제
- 방문자가 자신의 현재 순번과 호출 상태를 즉시 확인하기 어려운 문제
- 부스 운영자가 호출 대상, 도착 확인 대상, 입장 중 대상을 수기로 관리해야 하는 문제
- 행사 운영자가 부스 위치와 혼잡도를 한 화면에서 파악하기 어려운 문제

## 사용 대상

### 방문자
- 엔트리 코드로 행사 방문자 인증
- 부스 목록·상세·지도 조회
- 부스 대기 등록, 취소, 순번 미루기
- 호출 후 QR 스캔을 통한 도착 확인
- 내 대기 현황, 예상 대기 시간, 호출 상태 확인

근거: `AuthService.visitorEnter`, `WaitingController`, `QrService.scanQr`, `fe/freeline-user/src/features/api/*.ts`

### 부스 운영자
- 부스 관리자 로그인
- 부스 대기열 대시보드 조회
- 다음 대기자 호출
- 도착 확인 완료 사용자 입장 처리
- 대기 취소, 이용 종료 처리
- SSE 기반 대기열 변경 이벤트 구독

근거: `BoothManagerController`, `BoothManagerService`, `BoothManagerSseService`, `fe/freeline-booth/src/hooks/useWaitingSSE.ts`

### 행사 운영자
- 행사 생성·수정·삭제
- 행사 운영 정책 설정
- 부스 생성·수정·삭제, CSV 일괄 등록
- 부스 관리자 계정 생성
- 행사 지도 업로드, 부스 영역 매핑
- 엔트리 코드 발급
- 리포트·대시보드 확인

근거: `EventController`, `EventService`, `BoothController`, `BoothMapController`, `AuthController`, `ReportController`

## 핵심 기능

- 대기 등록: 동일 부스 중복 대기 방지, 1인 활성 대기 최대 3개 제한, 부스별 최대 대기 인원 제한
- 대기 상태 처리: `WAITING`, `CALLED`, `REGISTERED`, `ENTERED`, `EXITED`, `EXPIRED`, `CANCELED`
- 호출 처리: 부스별 호출 가능 수만큼 다음 대기자를 `CALLED`로 전환
- QR 도착 확인: 활성 부스 QR 검증 후 `CALLED` 상태 사용자를 `REGISTERED`로 전환
- 실시간 운영자 화면: RabbitMQ 대기 이벤트, SSE 소비자, Redis pub/sub를 통해 부스 운영자 화면 갱신
- FCM 알림: 호출, QR 체크 리마인더, 만료, 퇴장 필요 알림
- 부스 지도: 행사 지도 이미지와 부스 사각 영역 좌표 비율 저장, 지도 위 대기 인원·예상 대기 시간 표시
- 인증/인가: JWT, Redis refresh token/blacklist, `EVENT_ADMIN`, `BOOTH_ADMIN`, `VISITOR` 역할

## 기술 스택

- Backend: Java 21, Spring Boot 4, Spring MVC, Spring Security, Spring Data JPA, Validation
- Database: PostgreSQL
- Cache/Realtime/Queue: Redis, RabbitMQ, SSE
- Notification: Firebase Admin SDK, FCM
- QR/Identity: 자체 QR payload 문자열, 엔트리 코드, JWT
- Frontend: Expo React Native 방문자 앱, Next.js 부스 운영자 웹, Next.js 행사 운영자 웹
- Infra/DevOps: Docker Compose, Nginx, Jenkins, Prometheus, Grafana, Hadoop/Hive/Flume, k6
- Documentation/Test: Springdoc OpenAPI, JUnit, Mockito, Testcontainers, RestAssured

## 팀 구성과 개발 기간

- 팀 구성: TODO_TEAM_SIZE
- 개발 기간: TODO_FREELINE_PERIOD
- 실제 담당 PR/commit 범위: TODO_USER_COMMIT_RANGE

위 항목은 코드만으로 확인되지 않았다. 공개 포트폴리오 반영 전 사용자가 직접 채워야 한다.

## 내 담당 영역

- TODO_USER_ROLE
- 후보 영역: 대기열 API, QR 도착 확인, SSE/FCM 알림, 부스 지도, 행사/부스 관리, 인프라 중 실제 담당 범위 확인 필요

## 포트폴리오 3문장 요약

1. FreeLine은 축제·박람회 현장의 물리 대기줄을 모바일 대기열로 전환하기 위한 부스 대기열 관리 서비스입니다.
2. 백엔드는 대기 등록, 호출, QR 도착 확인, 입장, 취소, 만료 상태를 명시적으로 분리하고 RabbitMQ, SSE, FCM으로 운영자 화면과 방문자 알림을 연결했습니다.
3. Redis는 인증 토큰/이메일 인증뿐 아니라 QR 스캔 중복 방지와 SSE 멀티 인스턴스 pub/sub에 사용되며, PostgreSQL에는 행사·부스·방문자·대기·QR·지도·리포트 데이터가 저장됩니다.

## 공개 포트폴리오에 넣어도 되는 표현

- "대기 상태 전이를 코드로 명시하고, 잘못된 순서의 입장·취소·퇴장 처리를 예외로 방어했습니다."
- "RabbitMQ 이벤트를 SSE와 FCM 소비자로 분기해 부스 운영자 화면 갱신과 방문자 푸시 알림을 처리했습니다."
- "QR payload는 prefix, 목적, 버전, boothId, qrKey로 구성하고 서버에서 활성 QR과 호출 상태를 검증했습니다."
- "부스 지도는 이미지 위 좌표 비율을 저장해 화면 크기에 관계없이 부스 영역을 표시할 수 있도록 설계되었습니다."

## 과장되거나 조심해야 할 표현

- "완전한 동시성 보장": 대기 순번 계산은 `findTopByBoothIdOrderByWaitingNumberDesc` 후 저장 방식이며 DB 락/유니크 제약은 코드상 확인되지 않는다.
- "Redis 기반 대기열": 대기열 자체는 PostgreSQL `booth_waiting` 중심이다. Redis는 QR 락, 인증/토큰, SSE pub/sub에 사용된다.
- "READY 상태": 실제 대기 상태 enum에는 `READY`가 없고 호출 후 도착 확인 상태는 `REGISTERED`다.
- "CANCELLED": 실제 enum 명칭은 `CANCELED`다.
- "실시간 혼잡도 전체 구현": 방문자 지도/카드 혼잡도 표시는 확인되지만 행사 운영 대시보드 일부 집계는 임시값 주석이 있다.
