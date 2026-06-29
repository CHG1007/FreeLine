# FreeLine 아키텍처 분석

## 전체 시스템 아키텍처

FreeLine은 하나의 Spring Boot 백엔드와 세 종류의 프론트엔드로 구성된다.

- 방문자 앱: `fe/freeline-user`, Expo React Native, Expo Router
- 부스 운영자 웹: `fe/freeline-booth`, Next.js
- 행사 운영자 웹: `fe/freeline-super`, Next.js
- 백엔드: `be/Freeline`, Java 21, Spring Boot 4
- DB: PostgreSQL, `ddl.sql` 기반 테이블
- Redis: 인증/토큰, QR 중복 스캔 락, QR 재발급 cooldown, SSE pub/sub
- RabbitMQ: 대기 상태 변경 이벤트를 SSE/FCM/만료 처리 큐로 분배
- SSE: 부스 운영자 화면의 대기열 실시간 갱신
- FCM: 방문자 앱 푸시 알림
- 파일 저장: Cloudflare R2 호환 S3 SDK
- 분석/리포트: HDFS, Hive, Flume, Hadoop, Report 도메인
- 배포/운영: Docker Compose, Nginx, Jenkins, Prometheus, Grafana

근거: `build.gradle`, `application.yml`, `infra/backend/docker-compose.yml`, `infra/frontend/docker-compose.yml`, `infra/nginx/conf.d/default.conf.template`

## 프론트엔드 구조

### 방문자 앱

- Expo React Native 앱이다.
- 엔트리 코드 인증, 홈, 지도, 내 예약, 부스 상세, QR 스캔, 알림 토큰 등록 기능을 가진다.
- API 모듈은 `fe/freeline-user/src/features/api`에 분리되어 있다.
- QR 스캔 화면은 `fe/freeline-user/app/qr/scan.tsx`, QR API 호출은 `fe/freeline-user/src/features/api/qr.ts`에 있다.
- 지도 화면은 `fe/freeline-user/app/(tabs)/map.tsx`, 지도 캔버스는 `EventMapCanvas.tsx`다.

### 부스 운영자 웹

- Next.js 앱이며 `/booth` basePath가 설정되어 있다.
- 부스 운영 대시보드, 대기열 호출/입장/취소, QR 표시, 리포트 화면을 가진다.
- SSE hook은 `fe/freeline-booth/src/hooks/useWaitingSSE.ts`에 있다.
- API 모듈은 `fe/freeline-booth/src/lib/api/*.ts`에 있다.

### 행사 운영자 웹

- Next.js 앱이며 행사, 부스, 티켓, 운영, 지도, 리포트 관리 화면을 가진다.
- 부스 지도 편집은 `fe/freeline-super/src/components/MapAreaEditor.tsx`, `BoothMapEditor.tsx`에서 확인된다.
- API 모듈은 `fe/freeline-super/src/lib/api/*.ts`에 있다.

## 백엔드 주요 패키지 구조

- `common.config`: Security, RabbitMQ, Firebase, Cloudflare, Swagger, SSE 설정
- `common.event.waiting`: 대기 상태 변경 이벤트 감지, 발행, 메시지 모델
- `common.security`: JWT 인증 필터와 토큰 provider
- `domain.auth`: 행사 관리자, 부스 관리자, 방문자 엔트리 코드 인증
- `domain.booth`: 부스, 부스 정책, 부스 이미지, 부스 대기 현황
- `domain.waiting`: 대기 등록/호출/취소/미루기/입장/퇴장/예상 시간
- `domain.qr`: 부스 QR 생성/재발급/스캔
- `domain.boothmanager`: 부스 운영자 대시보드와 SSE
- `domain.pushnotification`: FCM 토큰 저장, 푸시 발송, 대기 이벤트 소비자
- `domain.boothmap`: 행사 지도 이미지, 부스 영역 매핑, AI 지도 분석 연동
- `domain.event`: 행사와 행사 정책, 운영 대시보드
- `domain.report`: Hadoop/Hive 기반 분석 결과 조회

## 핵심 도메인 구조

### Event

- 행사 생성/수정/삭제, 운영 정책 설정, 엔트리 코드 조회, 대시보드를 담당한다.
- 행사 상태는 `DRAFT`, `READY`, `OPEN`, `CLOSED`, `CANCELED`로 확인된다.
- 행사를 `OPEN`으로 바꿀 때 지도 이미지 존재를 검증한다.
- 행사를 `CLOSED` 또는 `CANCELED`로 바꾸면 활성 대기들을 `CANCELED` 또는 `EXITED`로 정리한다.

근거: `EventController`, `EventService`, `EventStatus`, `EventPolicy`

### Booth

- 부스 생성, CSV 일괄 등록, 조회, 상세, 정책, 긴급 마감, 이미지, 삭제 기능을 가진다.
- 부스별 정책은 `BoothPolicy`, 행사 기본 정책은 `EventPolicy`로 분리된다.
- 부스 이름 중복은 정규화한 이름 기준으로 검사한다.

근거: `BoothController`, `BoothService`, `BoothPolicy`, `BoothRepository`

### Queue / Waiting

- 대기열은 `booth_waiting` 테이블과 `BoothWaiting` 엔티티 중심이다.
- 대기 생성 시 같은 부스 중복 대기, 1인 최대 3개 활성 대기, 부스별 최대 대기 수를 검증한다.
- 호출 시 현재 앞큐 수와 정책의 `callCount`를 비교해 남은 슬롯만큼 호출한다.
- QR 도착 확인 후 `REGISTERED`, 운영자 입장 처리 후 `ENTERED`, 이용 종료 후 `EXITED`로 전이된다.

근거: `WaitingService`, `WaitingController`, `BoothWaiting`, `WaitingStatus`

### User / Guest / Admin

- 역할은 `EVENT_ADMIN`, `BOOTH_ADMIN`, `VISITOR`다.
- 방문자는 엔트리 코드로 인증한다.
- 행사 운영자는 이메일 인증 후 회원가입한다.
- 부스 운영자는 행사 운영자가 생성한 부스 관리자 계정으로 접근한다.
- Redis에 refresh token, logout blacklist, 이메일 인증 상태를 저장한다.

근거: `AuthService`, `AuthController`, `Role`, `SecurityConfig`, `JwtAuthenticationFilter`

### QR

- QR payload는 `FREELINE|FRONT_QUEUE_ARRIVAL|v1|{boothId}|{qrKey}` 형식이다.
- 부스 QR은 `booth_qr` 테이블에 저장되며 상태는 `ACTIVE`, `REISSUED`, `EXPIRED`다.
- 재발급 cooldown과 스캔 중복 방지는 Redis 키로 처리한다.

근거: `QrService`, `QrCodeUtil`, `QrPurpose`, `BoothQrStatus`

### Notification

- 방문자 앱 FCM 토큰을 저장하거나 갱신한다.
- 대기 상태 이벤트 중 `WAITING_CALLED`, `WAITING_ENTERED`, `WAITING_EXPIRED`를 소비해 FCM 알림을 보낸다.
- 호출 중간 리마인더, 입장 후 퇴장 리마인더는 RabbitMQ delay queue로 예약한다.

근거: `PushNotificationController`, `PushNotificationService`, `WaitingFcmEventConsumer`, `WaitingFcmDelayPublisher`

### Map / Layout / Congestion

- 지도 이미지는 `event_maps`, 부스 영역 좌표는 `booth_map_areas`에 저장한다.
- 좌표는 `xRatio`, `yRatio`, `widthRatio`, `heightRatio`의 비율 값이다.
- 방문자 지도 응답에는 부스별 대기 인원과 예상 대기 시간이 포함된다.
- AI Vision 서버 연동으로 지도 이미지에서 부스 후보 영역을 draft로 생성하는 코드가 있다.

근거: `BoothMapService`, `BoothMapController`, `EventMap`, `BoothMapArea`, `AiVisionClient`

## API 요청 흐름

### 방문자 대기 등록

1. 방문자 앱이 `/api/v1/booths/{boothId}/waitings` 요청
2. `WaitingController.createWaiting`
3. `WaitingService.createWaiting`
4. 행사 OPEN 여부, 동일 부스 중복, 1인 최대 3개, 부스 최대 대기 수 검증
5. 다음 waitingNumber 계산 후 `BoothWaiting` 저장
6. `WaitingEventDispatcher`로 상태 변경 이벤트 발행
7. RabbitMQ listener가 SSE/FCM 대상으로 분기

### 부스 운영자 호출

1. 부스 운영자 웹이 `/api/v1/booth-managers/booths/{boothId}/waitings/call-next` 또는 `/api/v1/booths/me/waitings/call` 요청
2. `BoothAccessService`가 부스 접근 권한 검증
3. `WaitingService.callNextWaiting`
4. 호출 가능 슬롯 계산
5. 다른 부스 앞큐/입장 상태에 있는 방문자 제외
6. `WAITING`을 `CALLED`로 전환하고 만료 시각 저장
7. RabbitMQ → SSE/FCM/만료 예약 처리

### QR 도착 확인

1. 방문자 앱이 `/api/v1/qr/scan`에 QR 문자열 전송
2. `QrService.scanQr`
3. QR payload 파싱 및 prefix/purpose/version 검증
4. Redis `qr:scan:lock:booth:{boothId}:visitor:{visitorId}` 락 획득
5. 활성 QR과 `CALLED` 대기 존재 확인
6. 호출 만료 검증
7. `REGISTERED` 상태로 전환
8. 상태 변경 이벤트 발행 후 Redis 락 삭제

### 부스 운영자 SSE

1. 부스 운영자 웹이 `/api/v1/booth-managers/booths/{boothId}/subscribe` 구독
2. `BoothManagerSseService.subscribe`가 `SseEmitter` 등록
3. 대기 상태 변경 이벤트가 RabbitMQ `waiting.sse.queue`로 전달
4. `BoothManagerWaitingEventConsumer`가 FRONT_QUEUE/IN_USE 섹션 이벤트로 변환
5. `BoothManagerSseService`가 Redis channel에 publish
6. `BoothManagerRedisSubscriber`가 Redis 메시지를 받아 해당 인스턴스의 SSE emitter에 broadcast

## DB/Redis/외부 API/인프라 연동

- PostgreSQL: 행사, 부스, 방문자, 대기, QR, FCM 토큰, 지도, 리포트 결과 저장
- Redis: refresh token, logout blacklist, 이메일 인증, QR scan lock, QR reissue cooldown, 부스 운영자 SSE pub/sub
- RabbitMQ: `waiting.events` exchange, `waiting.sse.queue`, `waiting.fcm.queue`, delay/dead-letter queue
- Firebase: FCM 발송
- Cloudflare R2: 행사/부스/지도 이미지 업로드
- AI Vision: 지도 이미지 분석 API, `AI_VISION_URL`
- Hadoop/Hive/Flume: 로그와 DB dump 기반 리포트 분석
- Nginx: backend/frontend/booth/super/swagger/grafana/prometheus reverse proxy

## 다이어그램으로 만들면 좋은 요소

- 방문자 대기 등록부터 호출, QR 도착 확인, 입장, 퇴장까지의 상태 전이도
- RabbitMQ 이벤트가 SSE/FCM/만료 처리로 분기되는 구조도
- Redis 사용 위치: 인증/QR/SSE pub-sub
- 부스 지도 이미지와 부스 좌표 ratio overlay 구조
- 전체 배포 구조: Nginx, backend, frontend, DB, Redis, RabbitMQ, monitoring

## 확인된 구현과 주의점

- SSE 사용: 확인됨. `SseEmitter`, `TEXT_EVENT_STREAM_VALUE`, 부스 운영자 구독 endpoint가 있다.
- WebSocket 사용: 코드상 확인되지 않음.
- FCM 사용: 확인됨. Firebase Admin SDK와 `PushNotificationService`가 있다.
- Redis 대기열 사용: 확인되지 않음. 대기열 원장은 PostgreSQL이다.
- Redis lock 사용: QR 스캔 중복 방지에 `setIfAbsent` 사용 확인.
- Redis pub/sub 사용: SSE 멀티 인스턴스 브로드캐스트용으로 확인.
- DB 트랜잭션: 서비스 단위 `@Transactional` 사용 확인.
- DB 락/비관적 락: 대기 등록 순번 계산에서 명시적 락은 확인되지 않음.
