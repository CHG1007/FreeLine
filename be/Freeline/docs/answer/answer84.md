# FreeLine FCM 푸시 알림 로직 및 DB 구조 분석 보고서

## 0. 분석 범위와 결론 요약

분석 대상은 백엔드 `be/Freeline`의 `pushnotification` 도메인, 대기 상태 이벤트 발행/소비 흐름, Firebase 설정, DB DDL, 그리고 모바일 앱의 FCM 토큰 등록 흐름이다.

핵심 결론은 다음과 같다.

- FCM 자동 발송은 대기 상태 이벤트 중 `WAITING_CALLED`, `WAITING_ENTERED`, `WAITING_EXPIRED`를 대상으로 한다.
- 실제 알림 종류는 `FRONT_QUEUE_CALLED`, `QR_CHECK_REMINDER`, `EXIT_ACTION_REQUIRED`, `WAITING_EXPIRED` 네 가지다.
- 토큰은 `visitors` 테이블에 직접 저장하지 않고 별도 `fcm_token` 테이블에 저장한다.
- 구조상 `visitor_id` 기준으로 여러 토큰을 조회하므로 한 방문자가 여러 기기 토큰을 가질 수 있다. 다만 `device_id`는 전역 유니크라서 같은 기기는 하나의 토큰 레코드만 유지된다.
- 모바일 앱은 방문자 세션의 `visitorId`가 준비되면 권한 요청 후 기기 FCM 토큰을 받아 `POST /api/v1/push-notifications/tokens`로 등록한다. 이후 Expo의 토큰 변경 리스너가 토큰 갱신을 다시 전송한다.
- FCM 전송 실패 시 `Unregistered` 같은 Firebase 세부 오류를 판별해서 토큰을 삭제하거나 무효화하는 로직은 현재 구현되어 있지 않다. 모든 발송 예외는 `INTERNAL_SERVER_ERROR`로 감싸진다.
- Firebase 인증키는 `.json` 파일 경로를 직접 주입하는 방식이 아니라, 서비스 계정 JSON을 Base64 문자열로 환경변수에 넣고 서버에서 디코딩하는 방식이다.

---

## 1. FCM 발송 트리거 및 비즈니스 로직

### 1-1. 전체 이벤트 중 FCM 대상 이벤트

대기 이벤트 타입은 `WaitingEventType`에 정의되어 있다.

근거 파일:

- `be/Freeline/src/main/java/com/freeline/common/event/waiting/model/WaitingEventType.java`

정의상 FCM 대상 여부는 enum의 세 번째 값 `fcmTarget`으로 구분한다.

| WaitingEventType | 설명 | SSE 대상 | FCM 대상 |
|---|---:|---:|---:|
| `WAITING_CREATED` | 대기 생성 | false | false |
| `WAITING_CALLED` | 앞큐 호출 | true | true |
| `WAITING_REGISTERED` | 도착 확인 | true | false |
| `WAITING_ENTERED` | 입장 완료 | true | true |
| `WAITING_EXITED` | 이용 종료 | true | false |
| `WAITING_EXPIRED` | 호출 만료 | true | true |
| `WAITING_CANCELED` | 대기 취소 | true | false |
| `WAITING_REORDERED` | 대기 순서 변경 | false | false |

따라서 현재 자동 FCM 발송 대상 이벤트는 다음 3개다.

1. `WAITING_CALLED`
2. `WAITING_ENTERED`
3. `WAITING_EXPIRED`

`WAITING_REGISTERED`, `WAITING_EXITED`, `WAITING_CANCELED`는 SSE 대상이지만 FCM 대상은 아니다. `WAITING_CREATED`, `WAITING_REORDERED`는 FCM/SSE 모두 대상이 아니다.

### 1-2. 이벤트 발행 흐름

대기 상태가 바뀌면 각 서비스에서 `WaitingEventDispatcher.dispatch()`를 호출한다. 이후 `WaitingEventPublishListener`가 트랜잭션 커밋 이후 이벤트를 RabbitMQ 채널로 발행한다.

근거 파일:

- `be/Freeline/src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
- `be/Freeline/src/main/java/com/freeline/domain/waiting/service/WaitingStatusPersistenceService.java`
- `be/Freeline/src/main/java/com/freeline/domain/qr/service/QrService.java`
- `be/Freeline/src/main/java/com/freeline/common/event/waiting/publisher/WaitingEventPublishListener.java`

주요 발생 지점은 다음과 같다.

| 발생 상황 | 상태 변화 | 발행 이벤트 | FCM 여부 |
|---|---|---|---|
| 방문자가 대기 등록 | `NONE -> WAITING` | `WAITING_CREATED` | 발송 안 함 |
| 부스 관리자가 다음 대기 호출 | `WAITING -> CALLED` | `WAITING_CALLED` | 발송 |
| 방문자가 QR 도착 확인 | `CALLED -> REGISTERED` | `WAITING_REGISTERED` | 발송 안 함 |
| 부스 관리자가 입장 처리 | `REGISTERED -> ENTERED` | `WAITING_ENTERED` | 지연 발송 예약 |
| 방문자/관리자가 퇴장 처리 | `ENTERED -> EXITED` | `WAITING_EXITED` | 발송 안 함 |
| 호출 유효시간 만료 | `CALLED -> EXPIRED` | `WAITING_EXPIRED` | 발송 |
| 방문자/관리자가 대기 취소 | 상태 -> `CANCELED` | `WAITING_CANCELED` | 발송 안 함 |

`WaitingEventPublishListener`는 `message.eventType().isFcmTarget()`이 true인 경우 `WaitingEventChannel.FCM`으로 메시지를 발행한다. 이 메시지는 RabbitMQ의 `waiting.fcm.queue`로 전달되고 `WaitingFcmEventConsumer`가 소비한다.

### 1-3. 자동 FCM 소비 흐름

자동 FCM 발송의 핵심 소비자는 다음 파일이다.

- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/service/WaitingFcmEventConsumer.java`

이 클래스는 `@RabbitListener(queues = "${app.rabbitmq.waiting.fcm-queue:waiting.fcm.queue}")`로 FCM 큐를 구독한다. 처리 분기는 다음과 같다.

| 수신 이벤트 | 즉시/지연 | 발송 알림 타입 | 동작 |
|---|---|---|---|
| `WAITING_CALLED` | 즉시 | `FRONT_QUEUE_CALLED` | 호출된 방문자에게 부스로 오라는 알림 발송 |
| `WAITING_CALLED` | 지연 | `QR_CHECK_REMINDER` | 호출 유효시간의 절반이 지난 시점에 QR 도착 확인 리마인더 예약 |
| `WAITING_ENTERED` | 지연 | `EXIT_ACTION_REQUIRED` | 부스 체류 시간 정책이 지나면 퇴장 버튼 안내 알림 예약 |
| `WAITING_EXPIRED` | 즉시 | `WAITING_EXPIRED` | 호출 시간 내 도착 확인이 없어 대기 만료 알림 발송 |

세부 로직은 다음과 같다.

#### `WAITING_CALLED`

1. `PushNotificationType.FRONT_QUEUE_CALLED`를 즉시 발송한다.
2. 발송 성공 또는 토큰 없음(`PUSH_NOTIFICATION_TOKEN_NOT_FOUND`)인 경우에도 QR 리마인더 지연 작업은 예약할 수 있다.
3. 리마인더 시간은 `calledAt`과 `callExpiresAt` 사이의 절반 지점으로 계산한다.
4. 지연 메시지에는 `expectedStatus = CALLED`, `validUntil = callExpiresAt`, `notificationType = QR_CHECK_REMINDER`가 담긴다.

즉, 사용자가 호출된 뒤 아직 QR 도착 확인을 하지 않고 호출 유효시간이 남아 있으면 중간 시점에 다시 알림을 받을 수 있도록 설계되어 있다.

#### `WAITING_ENTERED`

1. 즉시 푸시를 보내지 않는다.
2. 부스 체류 시간 정책(`stayTimeSeconds`)을 조회한다.
3. 체류 시간이 0보다 크면 `enteredAt + stayTimeSeconds` 시점에 `EXIT_ACTION_REQUIRED` 지연 알림을 예약한다.
4. 지연 메시지에는 `expectedStatus = ENTERED`가 들어간다.

즉, 입장 완료 자체를 알리는 푸시는 없고, “아직 이용 중이면 그대로 두고, 아니라면 퇴장 버튼을 눌러달라”는 후속 행동 유도 알림만 지연 발송한다.

#### `WAITING_EXPIRED`

1. `PushNotificationType.WAITING_EXPIRED`를 즉시 발송한다.
2. 별도 지연 알림은 예약하지 않는다.

호출 만료 이벤트는 `WaitingStatusPersistenceService.expireWaiting()`에서 발생한다. 이 메서드는 현재 상태가 `CALLED`일 때 `EXPIRED`로 바꾸고 `WAITING_EXPIRED` 이벤트를 발행한다.

### 1-4. 지연 FCM 처리 흐름

지연 FCM은 다음 두 파일이 담당한다.

- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/service/WaitingFcmDelayPublisher.java`
- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/service/WaitingFcmDelayedConsumer.java`

`WaitingFcmDelayPublisher`는 RabbitMQ 메시지의 `expiration` 값을 지연 시간(ms)으로 설정해 `waiting.fcm.delay.queue`에 넣는다. 해당 큐는 TTL 만료 후 dead-letter routing을 통해 `waiting.fcm.delayed.queue`로 메시지를 넘긴다.

`WaitingFcmDelayedConsumer`는 지연 큐를 소비하면서 다음 방어 조건을 확인한다.

- `waitingId`, `notificationType`이 없으면 스킵
- FCM 설정이 없으면 스킵
- `QR_CHECK_REMINDER`인데 `validUntil`이 없거나 이미 지났으면 스킵
- `expectedStatus`가 있고 현재 대기 상태가 기대 상태와 다르면 스킵
- `NOT_FOUND`, `PUSH_NOTIFICATION_NOT_CONFIGURED`, `PUSH_NOTIFICATION_TOKEN_NOT_FOUND`, `PUSH_NOTIFICATION_WAITING_STATUS_MISMATCH`, `INVALID_INPUT`은 재시도하지 않고 스킵

이 구조 때문에 QR 리마인더는 이미 도착 확인했거나 만료된 사용자에게 뒤늦게 발송되지 않고, 퇴장 안내도 이미 퇴장 처리된 사용자에게 발송되지 않는다.

### 1-5. 알림 제목과 본문 구성 방식

알림 타입과 기본 메시지는 `PushNotificationType` enum에 정의되어 있다.

근거 파일:

- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/entity/PushNotificationType.java`

| PushNotificationType | Title | Body |
|---|---|---|
| `WAITING_EXPIRED` | `대기 만료` | `호출 시간 안에 도착 확인이 없어 대기가 만료되었어요.` |
| `FRONT_QUEUE_CALLED` | `앞큐 호출` | `%s 부스로 와주세요.` |
| `EXIT_ACTION_REQUIRED` | `부스 이용 종료 안내` | `아직 부스를 이용중이신가요? 아니라면 반드시 부스 퇴장 버튼을 눌러주세요! 다른 대기가 움직이지 않아요!` |
| `QR_CHECK_REMINDER` | `QR 도착 확인 안내` | `혹시 도착하셨나요? 그럼 QR을 반드시 체크해주세요!` |

제목은 `resolveTitle()`에서 항상 enum의 기본 제목을 반환한다.

본문은 `resolveBody(boothName, customMessage)`에서 결정된다.

- `customMessage`가 있으면 기본 메시지 대신 `customMessage`를 그대로 사용한다.
- `FRONT_QUEUE_CALLED`는 기본 본문 템플릿에 부스 라벨을 삽입한다.
- 그 외 타입은 기본 본문을 그대로 사용한다.

부스 라벨은 `PushNotificationService.resolveBoothLabel()`에서 결정된다.

- `booth.locationCode`가 있으면 `locationCode` 사용
- 없으면 `booth.name` 사용

따라서 `FRONT_QUEUE_CALLED`의 실제 본문 예시는 다음과 같다.

- `A-12 부스로 와주세요.`
- `굿즈샵 부스로 와주세요.`

### 1-6. FCM 메시지 payload 구성

실제 Firebase 메시지는 `FirebasePushNotificationSender`에서 생성한다.

근거 파일:

- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/service/FirebasePushNotificationSender.java`

구성 방식은 다음과 같다.

- `Message.builder()`
- `.setToken(fcmToken)`
- `.setNotification(Notification.builder().setTitle(title).setBody(body).build())`
- `.putAllData(data)`
- `firebaseMessaging.send(message)`

추가 data payload는 `PushNotificationService.buildNotificationData()`에서 만든다.

공통 data:

- `type`: 알림 타입 enum 이름
- `waitingId`: 대기 ID
- `visitorId`: 방문자 ID
- `boothId`: 부스 ID

추가 data:

- `expiredAt`: `waiting.callExpiresAt`이 존재할 때만 포함

---

## 2. 데이터베이스 스키마 설계: FCM 토큰 관리

### 2-1. 저장 테이블과 컬럼

FCM 토큰은 `visitors` 테이블이 아니라 별도 `fcm_token` 테이블에 저장된다.

근거 파일:

- `be/Freeline/src/main/resources/ddl.sql`
- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/entity/FcmToken.java`

DDL 구조는 다음과 같다.

```sql
CREATE TABLE IF NOT EXISTS fcm_token
(
    id BIGSERIAL PRIMARY KEY,
    visitor_id BIGINT NOT NULL,
    device_id VARCHAR(255) NOT NULL,
    fcm_token VARCHAR(500) NOT NULL,
    platform VARCHAR(20) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_fcm_token_visitor FOREIGN KEY (visitor_id)
        REFERENCES visitors (id) ON DELETE CASCADE,
    CONSTRAINT uq_fcm_token_device_id UNIQUE (device_id)
);

CREATE INDEX IF NOT EXISTS idx_fcm_token_visitor_id ON fcm_token (visitor_id);
```

엔티티 매핑은 다음과 같다.

| DB 컬럼 | Java 필드 | 설명 |
|---|---|---|
| `id` | `id` | 토큰 레코드 PK |
| `visitor_id` | `visitorId` | 방문자 ID |
| `device_id` | `deviceId` | 모바일 기기 고유 식별자 |
| `fcm_token` | `fcmToken` | FCM registration token |
| `platform` | `platform` | `ANDROID` 또는 `IOS` |
| `created_at`, `updated_at` | `BaseEntity` | 생성/수정 시각 |

`platform` enum은 `NotificationPlatform`이며 값은 `ANDROID`, `IOS`다.

### 2-2. 1:1 구조인지 1:N 구조인지

현재 설계는 `User` 또는 `Visitor` 테이블에 FCM 토큰 컬럼을 직접 넣는 1:1 구조가 아니다.

별도 `fcm_token` 테이블을 두고 `visitor_id`로 `visitors(id)`를 참조한다. `FcmTokenRepository.findAllByVisitorIdOrderByIdAsc(visitorId)`로 특정 방문자의 모든 토큰을 조회하고, `PushNotificationService.sendNotification()`은 조회된 모든 토큰에 대해 `sendToToken()`을 반복 호출한다.

따라서 의도와 동작은 다음과 같다.

- 방문자 1명은 여러 `fcm_token` 레코드를 가질 수 있다.
- 알림 발송 시 한 방문자의 모든 등록 기기에 발송한다.
- `device_id`는 전역 유니크이므로 같은 기기 ID는 중복 저장되지 않는다.
- 같은 기기에서 토큰이 갱신되면 기존 레코드가 업데이트된다.

다만 주의할 점이 있다.

현재 유니크 제약은 `(visitor_id, device_id)` 복합 유니크가 아니라 `device_id` 단독 유니크다. 따라서 동일 기기가 다른 방문자로 로그인하거나 다른 입장 코드로 접속하면 새 레코드가 추가되는 것이 아니라 기존 레코드의 `visitor_id`, `fcm_token`, `platform`이 갱신된다. 이 정책은 “한 물리 기기는 현재 마지막으로 등록한 방문자에게 귀속된다”는 의미에 가깝다.

---

## 3. 토큰 생명주기 및 예외 처리

### 3-1. 프론트엔드에서 토큰을 전달하는 시점

모바일 앱은 `SessionProvider`에서 `usePushRegistration(session.visitorId)`를 호출한다.

근거 파일:

- `fe/freeline-user/src/features/session/context.tsx`
- `fe/freeline-user/src/features/notifications/register-push.ts`
- `fe/freeline-user/src/features/api/notifications.ts`

흐름은 다음과 같다.

1. 방문자가 입장 코드 인증을 완료한다.
2. JWT access token에서 `visitorId`를 추출해 세션에 저장한다.
3. `SessionProvider`가 `session.visitorId`를 `usePushRegistration()`에 전달한다.
4. `visitorId`가 없거나 웹 환경이면 아무 작업도 하지 않는다.
5. Android에서는 알림 채널 `default`를 생성한다.
6. `Notifications.getPermissionsAsync()`로 알림 권한을 확인한다.
7. 권한이 없으면 `Notifications.requestPermissionsAsync()`로 요청한다.
8. 권한이 승인되면 `Notifications.getDevicePushTokenAsync()`로 기기 푸시 토큰을 가져온다.
9. `getDeviceId()`로 기기 ID를 얻는다.
10. 기존 등록 캐시와 다르면 `upsertPushToken()`을 호출한다.
11. Expo의 `Notifications.addPushTokenListener()`가 토큰 변경을 감지하면 같은 방식으로 다시 서버에 갱신 요청을 보낸다.

즉, 토큰 등록 시점은 “방문자 세션의 `visitorId`가 준비되고 네이티브 앱에서 알림 권한이 허용된 직후”이며, 이후 FCM 토큰이 변경될 때도 다시 등록된다.

### 3-2. 백엔드 토큰 저장 API

토큰 저장 API는 다음 컨트롤러에 있다.

근거 파일:

- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/controller/PushNotificationController.java`
- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/dto/request/FcmTokenUpsertReqDto.java`
- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/service/PushNotificationService.java`

API:

```http
POST /api/v1/push-notifications/tokens
Content-Type: application/json

{
  "visitorId": 21,
  "deviceId": "android-21d2f5d1",
  "fcmToken": "eYJhbGciOi...",
  "platform": "ANDROID"
}
```

요청 DTO 필수값:

- `visitorId`: 필수
- `deviceId`: 필수
- `fcmToken`: 필수
- `platform`: 필수

보안 설정상 이 API는 `SecurityConfig`에서 `permitAll()`로 열려 있다.

```java
.requestMatchers(HttpMethod.POST,
        "/api/v1/booths/*/waitings",
        "/api/v1/qr/scan",
        "/api/v1/push-notifications/tokens"
).permitAll()
```

저장 로직은 `PushNotificationService.upsertFcmToken()`에 있다.

1. `visitorRepository.existsById(visitorId)`로 방문자 존재 여부를 확인한다.
2. `fcmTokenRepository.findByDeviceId(deviceId)`로 기존 기기 레코드를 조회한다.
3. 기존 레코드가 있으면 `existing.updateToken(visitorId, fcmToken, platform)`으로 갱신한다.
4. 기존 레코드가 없으면 `PushNotificationConverter.toEntity(request)`로 새 엔티티를 만들어 저장한다.
5. 응답에는 `tokenId`, `visitorId`, `deviceId`, `platform`, `updatedAt`이 포함된다.

### 3-3. 발송 시 토큰 조회 방식

푸시 발송은 `PushNotificationService.sendNotification(waitingId, request)`에서 수행한다.

흐름은 다음과 같다.

1. `pushNotificationSender.isActive()`가 false면 `PUSH_NOTIFICATION_NOT_CONFIGURED` 예외 발생
2. `booth_waiting`에서 `waitingId` 조회
3. `booths`에서 부스 조회
4. `fcm_token`에서 `visitorId` 기준 전체 토큰 조회
5. 토큰이 없으면 `PUSH_NOTIFICATION_TOKEN_NOT_FOUND` 예외 발생
6. 알림 타입과 현재 대기 상태가 맞는지 검증
7. 제목/본문/data payload 구성
8. 모든 토큰에 대해 `pushNotificationSender.sendToToken()` 호출

상태 검증 규칙은 다음과 같다.

| 알림 타입 | 요구되는 현재 대기 상태 |
|---|---|
| `FRONT_QUEUE_CALLED` | `CALLED` |
| `QR_CHECK_REMINDER` | `CALLED` |
| `WAITING_EXPIRED` | `EXPIRED` |
| `EXIT_ACTION_REQUIRED` | `ENTERED` |

이 검증 때문에 지연 알림이 큐에 남아 있더라도 상태가 바뀐 뒤에는 발송되지 않는다.

### 3-4. 전송 실패와 만료 토큰 처리 여부

결론부터 말하면, `Unregistered` 같은 Firebase 만료/무효 토큰 에러를 판별해서 DB에서 토큰을 삭제하거나 비활성화하는 로직은 현재 없다.

근거 파일:

- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/service/FirebasePushNotificationSender.java`
- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/repository/FcmTokenRepository.java`
- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/service/PushNotificationService.java`

현재 `FirebasePushNotificationSender.sendToToken()`은 다음과 같이 모든 예외를 포괄적으로 잡는다.

```java
try {
    firebaseMessaging.send(message);
} catch (final Exception exception) {
    throw new PushNotificationException(ErrorCode.INTERNAL_SERVER_ERROR);
}
```

이 구현에는 다음 처리가 없다.

- `FirebaseMessagingException` 별도 catch
- `MessagingErrorCode.UNREGISTERED` 판별
- `MessagingErrorCode.INVALID_ARGUMENT` 등 무효 토큰 판별
- 실패한 `fcm_token` 레코드 삭제
- 실패한 토큰의 `is_active=false` 같은 무효화 컬럼 처리
- 마지막 실패 시각/실패 횟수 저장

또한 `FcmTokenRepository`에는 조회 메서드만 있다.

- `findByDeviceId(deviceId)`
- `findAllByVisitorIdOrderByIdAsc(visitorId)`

삭제 전용 메서드나 무효화 메서드는 정의되어 있지 않다. `fcm_token` DDL에도 `is_active`, `deleted_at`, `last_failed_at` 같은 생명주기 관리 컬럼이 없다.

따라서 현재 동작은 다음과 같다.

- 토큰이 없으면 발송 로직에서 `PUSH_NOTIFICATION_TOKEN_NOT_FOUND`를 발생시키거나, 자동 소비자에서 이를 스킵 가능한 사유로 처리한다.
- 토큰이 있으나 Firebase 발송 중 만료/무효 토큰 오류가 발생하면 `INTERNAL_SERVER_ERROR`로 추상화된다.
- 자동 FCM 큐 소비 중 이 예외가 발생하면 RabbitMQ 리스너 retry 정책에 따라 재시도되고, 최종 실패 시 dead-letter queue로 갈 수 있다.
- 그러나 문제 토큰 자체는 DB에 계속 남는다.

현재 `ErrorCode`에는 `PUSH_NOTIFICATION_SEND_FAILED`도 정의되어 있으나, 실제 `FirebasePushNotificationSender`는 이를 사용하지 않고 `INTERNAL_SERVER_ERROR`를 던진다. 이 점은 운영 관점에서 개선 여지가 있다.

---

## 4. 환경 설정 및 의존성

### 4-1. Firebase 의존성

Firebase Admin SDK 의존성은 Gradle에 포함되어 있다.

근거 파일:

- `be/Freeline/build.gradle`

```gradle
implementation 'com.google.firebase:firebase-admin:9.2.0'
```

### 4-2. Firebase 초기화 설정 클래스

Firebase 초기화는 다음 설정 클래스가 담당한다.

근거 파일:

- `be/Freeline/src/main/java/com/freeline/common/config/FirebaseConfig.java`
- `be/Freeline/src/main/java/com/freeline/common/config/properties/FirebaseProperties.java`

`FirebaseConfig`는 `@EnableConfigurationProperties(FirebaseProperties.class)`로 `firebase.*` 설정을 바인딩한다.

`FirebaseProperties` 구조:

```java
@ConfigurationProperties(prefix = "firebase")
public record FirebaseProperties(
        String projectId,
        String serviceAccountBase64
) {
}
```

초기화 조건:

```java
@ConditionalOnProperty(prefix = "firebase", name = "service-account-base64")
```

즉, `firebase.service-account-base64` 값이 존재할 때만 `FirebaseApp` 빈을 만든다.

초기화 방식:

1. `firebaseProperties.serviceAccountBase64()` 값을 읽는다.
2. 공백을 제거한다.
3. `Base64.getDecoder().decode(cleanBase64)`로 디코딩한다.
4. 디코딩된 바이트를 `ByteArrayInputStream`으로 감싼다.
5. `GoogleCredentials.fromStream(serviceAccount)`로 인증 정보를 만든다.
6. `FirebaseOptions.builder().setCredentials(...).setProjectId(projectId).build()`를 만든다.
7. 기존 `FirebaseApp`이 없으면 `FirebaseApp.initializeApp(options)`를 호출한다.
8. 이미 있으면 `FirebaseApp.getInstance()`를 재사용한다.
9. `FirebaseApp` 빈이 있으면 `FirebaseMessaging.getInstance(firebaseApp)`으로 `FirebaseMessaging` 빈을 만든다.

따라서 `.json` 파일을 서버 파일 시스템에 두고 path를 주입하는 방식이 아니라, 서비스 계정 JSON 전체를 Base64로 인코딩한 문자열을 환경변수로 주입하는 방식이다.

### 4-3. 환경변수 주입

`application.yml`에는 다음 설정이 있다.

```yaml
firebase:
  project-id: ${FIREBASE_PROJECT_ID:}
```

`service-account-base64`는 `application.yml`에 명시되어 있지 않지만, Spring Boot relaxed binding에 의해 환경변수 `FIREBASE_SERVICE_ACCOUNT_BASE64`가 `firebase.service-account-base64`로 매핑될 수 있다.

Docker Compose에는 다음 환경변수 주입이 있다.

근거 파일:

- `infra/backend/docker-compose.yml`

```yaml
FIREBASE_PROJECT_ID: ${FIREBASE_PROJECT_ID}
FIREBASE_SERVICE_ACCOUNT_BASE64: ${FIREBASE_SERVICE_ACCOUNT_BASE64}
```

즉 운영 환경에서는 Infisical 또는 `.env` 계층에서 다음 두 값을 제공해야 Firebase 발송이 활성화된다.

- `FIREBASE_PROJECT_ID`
- `FIREBASE_SERVICE_ACCOUNT_BASE64`

### 4-4. Firebase 미설정 시 동작

Firebase가 설정되지 않아 `FirebaseMessaging` 빈이 없으면 `PushNotificationConfig`가 `NoOpPushNotificationSender`를 등록한다.

근거 파일:

- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/config/PushNotificationConfig.java`
- `be/Freeline/src/main/java/com/freeline/domain/pushnotification/service/NoOpPushNotificationSender.java`

동작은 다음과 같다.

- `FirebaseMessaging` 빈 존재: `FirebasePushNotificationSender` 활성화
- `PushNotificationSender` 빈 없음: `NoOpPushNotificationSender` 등록
- `NoOpPushNotificationSender.isActive()`는 false 반환
- 자동 FCM consumer는 `isConfigured()`가 false이면 발송을 스킵
- 수동 발송 API는 `PUSH_NOTIFICATION_NOT_CONFIGURED` 예외 발생

이 설계 덕분에 로컬/테스트 환경에서 Firebase 키가 없어도 애플리케이션 부팅 자체는 실패하지 않는다.

---

## 5. RabbitMQ 기반 FCM 큐 구성

FCM은 직접 동기 호출만으로 연결되어 있지 않고, 대기 이벤트와 RabbitMQ 큐를 통해 비동기로 연결된다.

근거 파일:

- `be/Freeline/src/main/java/com/freeline/common/config/RabbitMqConfig.java`
- `be/Freeline/src/main/java/com/freeline/common/config/properties/RabbitMqWaitingProperties.java`
- `be/Freeline/src/main/resources/application.yml`

주요 큐/라우팅은 다음과 같다.

| 설정 | 기본값 | 용도 |
|---|---|---|
| `exchange` | `waiting.events` | 대기 이벤트 topic exchange |
| `fcmQueue` | `waiting.fcm.queue` | 즉시 FCM 이벤트 소비 큐 |
| `fcmDelayQueue` | `waiting.fcm.delay.queue` | 지연 FCM을 TTL로 보관하는 큐 |
| `fcmDelayedQueue` | `waiting.fcm.delayed.queue` | TTL 만료 후 실제 지연 FCM 소비 큐 |
| `fcmDeadLetterQueue` | `waiting.fcm.dlq` | FCM 처리 실패 DLQ |
| `fcmRoutingKeyPattern` | `waiting.fcm.*` | 즉시 FCM 라우팅 |
| `fcmDelayedRoutingKey` | `waiting.fcm.delayed` | 지연 FCM 라우팅 |
| `consumerMaxAttempts` | `3` | Rabbit listener 재시도 횟수 |

`RabbitMqConfig.waitingRabbitRetryInterceptor()`는 stateless retry를 사용하며 최대 재시도 후 `RejectAndDontRequeueRecoverer`로 넘긴다. 따라서 소비자가 처리하지 못한 예외는 재시도 후 DLQ로 이동할 수 있다.

---

## 6. 운영상 확인된 리스크와 개선 포인트

### 6-1. 무효 FCM 토큰 정리 미구현

가장 큰 운영 리스크는 만료/무효 토큰 정리 로직 부재다.

현재는 앱 삭제, 토큰 만료, 잘못된 토큰 등으로 Firebase가 `UNREGISTERED` 류 오류를 반환해도 토큰이 DB에 남는다. 그 결과 같은 방문자에게 발송할 때마다 동일한 실패가 반복될 수 있다.

개선 방향:

- `FirebasePushNotificationSender`에서 `FirebaseMessagingException`을 별도로 catch
- `exception.getMessagingErrorCode()`가 `UNREGISTERED`, `INVALID_ARGUMENT` 등 정리 대상인지 판별
- 실패 토큰을 식별할 수 있도록 sender에 `FcmToken` ID 또는 token 문자열을 함께 전달
- `FcmTokenRepository.deleteByFcmToken(...)` 또는 `markInvalid(...)` 계열 로직 추가
- 운영 추적을 위해 `last_failed_at`, `failure_count`, `is_active` 컬럼 도입 검토

### 6-2. `PUSH_NOTIFICATION_SEND_FAILED` 미사용

`ErrorCode`에는 `PUSH_NOTIFICATION_SEND_FAILED`가 정의되어 있지만 현재 Firebase 발송 실패는 `INTERNAL_SERVER_ERROR`로 변환된다.

개선 방향:

- 일반 발송 실패는 `PUSH_NOTIFICATION_SEND_FAILED`
- 설정 누락은 `PUSH_NOTIFICATION_NOT_CONFIGURED`
- 토큰 없음은 `PUSH_NOTIFICATION_TOKEN_NOT_FOUND`
- 무효 토큰은 별도 에러 코드 또는 내부 정리 후 스킵

처럼 오류 원인을 분리하면 API 응답, 로그, DLQ 분석이 쉬워진다.

### 6-3. 토큰 등록 API가 인증 없이 열려 있음

`POST /api/v1/push-notifications/tokens`는 현재 `permitAll()`이다. 모바일 앱 구조상 `visitorId`가 세션에서 나온 값을 사용하지만, API 자체는 인증 없이 임의 `visitorId`로 토큰 등록 요청을 보낼 수 있다.

개선 방향:

- 방문자 JWT 인증이 안정화되어 있다면 `visitorId`를 request body에서 받지 않고 인증 principal에서 추출
- 최소한 `visitorId`와 access token subject 일치 검증
- 익명 입장 코드 기반 흐름을 유지해야 한다면 등록 요청에 대한 별도 서명/검증 정책 검토

### 6-4. `device_id` 단독 유니크 정책의 의미 확인 필요

현재 `device_id`가 전역 유니크이므로 같은 기기가 다른 방문자로 재인증하면 기존 토큰 레코드의 `visitor_id`가 바뀐다.

이 정책이 의도한 것이라면 문제 없다. 하지만 동일 기기에서 여러 행사/입장 코드를 병행하거나 계정 전환 이력이 중요하다면 `(visitor_id, device_id)` 복합 유니크 또는 event 단위 토큰 정책을 검토해야 한다.

---

## 7. 최종 답변

질문별 최종 답은 다음과 같다.

1. FCM 발송 트리거는 `WAITING_CALLED`, `WAITING_ENTERED`, `WAITING_EXPIRED`다. `WAITING_CALLED`는 즉시 앞큐 호출 알림과 지연 QR 체크 리마인더를 만들고, `WAITING_ENTERED`는 지연 퇴장 안내 알림을 만들며, `WAITING_EXPIRED`는 즉시 대기 만료 알림을 보낸다.

2. FCM 토큰은 `fcm_token` 테이블의 `fcm_token` 컬럼에 저장된다. 관련 컬럼은 `visitor_id`, `device_id`, `fcm_token`, `platform`, `created_at`, `updated_at`이다. `visitors` 테이블에 직접 넣는 1:1 구조가 아니라 별도 토큰 테이블을 둔 구조이며, `visitor_id`로 여러 토큰을 조회해 모두 발송하므로 방문자 1명 대 기기 여러 개의 1:N 발송 구조다.

3. 토큰 저장 API는 `POST /api/v1/push-notifications/tokens`다. 모바일 앱은 방문자 세션의 `visitorId`가 준비되고 알림 권한이 승인되면 기기 토큰을 받아 이 API로 등록한다. 이후 푸시 토큰 변경 리스너가 동작하면 같은 API로 갱신한다. 전송 실패 시 `Unregistered` 같은 만료 토큰을 DB에서 삭제하거나 무효화하는 로직은 구현되어 있지 않다.

4. Firebase 초기화는 `FirebaseConfig`가 담당한다. `firebase.service-account-base64`가 있을 때 서비스 계정 JSON을 Base64 디코딩해 `GoogleCredentials.fromStream()`으로 읽고 `FirebaseApp.initializeApp(options)`를 호출한다. 인증키는 `.json` 파일 경로가 아니라 `FIREBASE_SERVICE_ACCOUNT_BASE64` 환경변수로 주입되는 방식이다.
