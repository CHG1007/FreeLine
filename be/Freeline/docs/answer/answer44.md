# 📡 알림(Notification) 시스템 분석 리포트

## 1. 구현 현황

현재 코드베이스에는 푸시 알림 기능의 뼈대가 아니라, 실제 발송까지 가능한 수준의 `pushnotification` 도메인이 이미 구현되어 있다. 다만 이 기능이 `Waiting` 도메인과 자동으로 연결되어 있지는 않다.

### 1-1. FCM 연동 설정 존재 여부

- `build.gradle`에 Firebase Admin SDK 의존성이 추가되어 있다.
  - `implementation 'com.google.firebase:firebase-admin:9.2.0'`
- Firebase 초기화 설정도 존재한다.
  - `src/main/java/com/freeline/common/config/FirebaseConfig.java`
  - `firebase.service-account-base64` 값이 존재하면 `FirebaseApp`과 `FirebaseMessaging` 빈을 생성한다.
  - 핵심 라인:
    - `@ConditionalOnProperty(prefix = "firebase", name = "service-account-base64")`
    - `FirebaseMessaging.getInstance(firebaseApp)`
- 푸시 발송기 선택 로직도 별도로 존재한다.
  - `src/main/java/com/freeline/domain/pushnotification/config/PushNotificationConfig.java`
  - `FirebaseMessaging` 빈이 있으면 `FirebasePushNotificationSender`를 사용하고, 없으면 `NoOpPushNotificationSender`로 fallback 한다.
  - 즉, 코드 구조상 “FCM이 설정된 환경에서는 실제 발송”, “설정이 없으면 발송 비활성화” 형태로 설계되어 있다.

### 1-2. 알림 발송 서비스 존재 여부

- 실제 발송 서비스는 `PushNotificationService`에 구현되어 있다.
  - 파일: `src/main/java/com/freeline/domain/pushnotification/service/PushNotificationService.java`
- 주요 동작:
  - `sendNotification(waitingId, request)`에서
    - 발송기 활성화 여부 확인
    - `BoothWaiting` 조회
    - 부스 정보 조회
    - 방문자 FCM 토큰 조회
    - 대기 상태와 알림 타입의 정합성 검증
    - title/body/data 생성
    - 모든 토큰에 대해 `pushNotificationSender.sendToToken(...)` 호출
- 지원하는 알림 타입:
  - `FRONT_QUEUE_CALLED`
  - `QR_CHECK_REMINDER`
  - `WAITING_EXPIRED`
  - `EXIT_ACTION_REQUIRED`
- 상태 검증도 구현되어 있다.
  - `CALLED` 상태에서만 보낼 수 있는 타입:
    - `FRONT_QUEUE_CALLED`, `QR_CHECK_REMINDER`, `WAITING_EXPIRED`
  - `ENTERED` 상태에서만 보낼 수 있는 타입:
    - `EXIT_ACTION_REQUIRED`

즉, “알림 서비스가 있는가?”라는 질문에 대한 답은 **예, 구현되어 있다**이다.

### 1-3. FCM 디바이스 토큰 저장/관리 로직 존재 여부

- 존재한다.
- 관련 구성:
  - Entity: `src/main/java/com/freeline/domain/pushnotification/entity/FcmToken.java`
  - Repository: `src/main/java/com/freeline/domain/pushnotification/repository/FcmTokenRepository.java`
  - Request DTO: `FcmTokenUpsertReqDto`
  - Controller API: `src/main/java/com/freeline/domain/pushnotification/controller/PushNotificationController.java`
- 토큰 저장 API:
  - `POST /api/v1/push-notifications/tokens`
- 저장 방식:
  - `deviceId` 기준으로 기존 토큰이 있으면 update
  - 없으면 신규 insert
- 저장 컬럼:
  - `visitor_id`
  - `device_id`
  - `fcm_token`
  - `platform`

즉, 방문자 앱에서 FCM 토큰을 서버에 등록하는 백엔드 API와 저장소는 이미 준비되어 있다.

### 1-4. 현재 구현 수준에 대한 종합 판단

현재 알림 시스템은 다음 단계까지 구현되어 있다.

1. Firebase Admin SDK 연결 구조 존재
2. 토큰 저장 API 존재
3. 알림 발송 서비스 존재
4. 알림 타입 및 상태 검증 존재
5. 수동 발송용 API 존재

따라서 알림 시스템 자체는 “초안” 수준이 아니라 **독립 실행 가능한 서브시스템 수준**까지 와 있다.  
하지만 아래 2번에서 설명하듯이, `Waiting` 호출 플로우와 자동 연동되지 않아 실사용 유저 플로우는 아직 완성되지 않았다.

## 2. Waiting 도메인 연동 상태

### 2-1. 관리자 호출(`CALLED`) 시 실제로 푸시 알림이 자동 발송되는가?

결론부터 말하면 **아니오. 현재 자동 발송되지 않는다.**

근거는 명확하다.

- 관리자 호출 API 흐름:
  - `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`
  - `PATCH /api/v1/booths/me/waitings/call`
  - 이 API는 `waitingService.callNextWaiting(boothId)`만 호출한다.
- 실제 호출 로직:
  - `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
  - `callNextWaiting(...)` 내부에서는
    - 다음 대기자 조회
    - 상태를 `WAITING -> CALLED`로 변경
    - `calledAt`, `callExpiresAt` 설정
    - 로그 기록
    - 응답 DTO 반환
  - 여기서 `PushNotificationService` 또는 `PushNotificationSender`를 주입받거나 호출하는 코드가 전혀 없다.

즉, 현재 `WaitingService.callNextWaiting()`는 **상태만 바꾸고 끝난다.**

### 2-2. 알림 시스템과 Waiting 도메인이 완전히 단절되어 있는가?

완전히 없는 것은 아니고, **수동 발송 API는 따로 존재하지만 자동 연결이 빠져 있는 상태**다.

- 별도 알림 발송 API:
  - `POST /api/v1/push-notifications/waitings/{waitingId}`
  - 구현 위치: `PushNotificationController`
- 이 API를 외부에서 별도로 호출하면, 해당 `waitingId` 기준으로 푸시 발송은 가능하다.

즉 현재 구조는 다음과 같다.

1. 관리자 호출 API가 대기 상태를 `CALLED`로 바꾼다.
2. 그러나 그 직후 알림 API를 내부에서 이어서 호출하지 않는다.
3. 따라서 “호출 상태 변경”과 “푸시 발송”은 현재 서로 분리된 두 기능이다.

정리하면, 현재는 **알림 시스템은 구현되어 있지만 Waiting 도메인과 자동 연동되지 않은 단절 상태**라고 보는 것이 맞다.

### 2-3. `CALLED` 외 다른 알림 타입도 자동 플로우가 붙어 있는가?

검색 결과 기준으로 보면, 이 부분도 대부분 아직 자동화되지 않았다.

- `FRONT_QUEUE_CALLED`, `QR_CHECK_REMINDER`, `WAITING_EXPIRED`, `EXIT_ACTION_REQUIRED` 타입은 enum과 서비스 검증 로직에는 존재한다.
- 하지만 이 타입들을 실제 비즈니스 이벤트 시점에 자동 호출하는 서비스 연결 코드는 거의 없다.
- 예를 들어:
  - `WAITING_EXPIRED` 타입은 존재하지만, `Waiting` 또는 스케줄러 쪽에서 “만료 시 자동 푸시 발송”하는 연결 코드는 확인되지 않았다.
  - `QrService`에는 호출 유효시간 만료 시 `WaitingStatus.EXPIRED`로 바꾸는 로직이 있지만, 그 직후 푸시 알림을 보내는 연결은 없다.

따라서 현재 알림 타입들은 “보낼 수 있는 타입 정의”는 되어 있지만, 실제 비즈니스 이벤트에 충분히 매핑되어 있지 않다.

## 3. 향후 구현/보완 필요 사항

### 3-1. 가장 중요한 미구현: `callNextWaiting()`에서 푸시 발송 연결

실제 사용자 경험을 완성하려면 최소한 아래 연결이 반드시 필요하다.

1. `WaitingService.callNextWaiting()`에서 `CALLED` 상태 변경 완료
2. 해당 `waitingId`로 `FRONT_QUEUE_CALLED` 푸시 발송
3. 토큰 없음/발송 실패 시 정책 결정
   - 호출 자체를 롤백할지
   - 호출은 성공 처리하고 알림만 실패 로그로 남길지

개인적으로는 이 로직을 서비스 직접 호출로 붙이는 것도 가능하지만, 운영 안정성을 생각하면 아래 방식이 더 안전하다.

- 도메인 이벤트 발행
- 비동기 알림 처리
- 필요 시 Outbox 패턴 적용

이유는 푸시 발송 실패가 외부 인프라 문제일 수 있기 때문이다. `callNextWaiting()` 트랜잭션 안에서 동기 발송을 붙이면 관리자 호출 UX가 외부 FCM 상태에 직접 영향을 받는다.

### 3-2. 알림 타입별 실제 트리거 구현 필요

현재 enum만 존재하거나 수동 발송만 가능한 상태이므로, 아래 트리거 로직을 추가해야 한다.

- `FRONT_QUEUE_CALLED`
  - 대기열 호출 직후 자동 발송
- `QR_CHECK_REMINDER`
  - `CALLED` 이후 일정 시간 경과 시 리마인드 발송
- `WAITING_EXPIRED`
  - 호출 유효시간 초과로 `EXPIRED` 처리될 때 자동 발송
- `EXIT_ACTION_REQUIRED`
  - `ENTERED` 상태 장기 유지 시 퇴장 유도 알림 발송

즉, 지금은 “알림 종류 정의”는 되어 있지만 “알림 발생 시점 오케스트레이션”이 비어 있다.

### 3-3. Firebase 설정 키 정리 필요

여기에는 설정 혼선 가능성이 있다.

- `FirebaseConfig.java`는 `firebase.service-account-base64`를 요구한다.
- 그런데 `application.yml`에는 현재 `firebase.service-account-path`만 선언되어 있다.
- 문서인 `Freeline.md`도 `service-account-path` 기준으로 설명하고 있다.
- 반면 `.local.env`, `Jenkinsfile`에는 `FIREBASE_SERVICE_ACCOUNT_BASE64`도 존재한다.

즉, 실제 런타임이 `BASE64` 값을 제공하면 동작할 수는 있지만, 설정 문서와 `application.yml` 표기가 코드와 완전히 일치하지 않는다.

이 상태의 문제점:

- 어떤 환경에서는 `PATH`만 넣고도 될 것처럼 오해할 수 있다.
- 하지만 현재 코드 기준 Firebase 초기화 조건은 `service-account-base64`라서, `PATH`만 있으면 `FirebaseApp`이 생성되지 않는다.
- 그 경우 `PushNotificationConfig`는 `NoOpPushNotificationSender`를 만들고, 실제 `sendNotification()` 호출 시 `PUSH_NOTIFICATION_NOT_CONFIGURED` 예외가 발생한다.

따라서 아래 중 하나로 반드시 통일해야 한다.

1. 코드도 `service-account-path`를 지원하게 수정
2. 설정/문서/application.yml을 모두 `service-account-base64` 기준으로 통일

### 3-4. 권한 검증 보완 필요

현재 `PushNotificationController`는 인증 자체는 받겠지만, 비즈니스 레벨 권한 검증은 약하다.

- `SecurityConfig` 기준 모든 일반 API는 `authenticated()`만 요구한다.
- 그런데 `PushNotificationController.upsertFcmToken()`은 인증 주체에서 visitorId를 추출하지 않고, 요청 바디의 `visitorId`를 그대로 사용한다.
- `sendNotification(waitingId, request)`도 “누가 이 대기 건에 대해 발송할 권한이 있는지”를 검증하지 않는다.

즉 현재 구조만 보면, **인증된 아무 사용자나 다른 방문자의 토큰을 등록/갱신하거나, 임의의 `waitingId`에 대해 알림 발송을 시도할 여지**가 있다.

최소 보완안:

- 토큰 등록 API는 `visitorId`를 body에서 받지 말고 JWT principal에서 추출
- 알림 발송 API는 booth 관리자 또는 내부 시스템 전용으로 제한
- `waitingId`가 호출자의 부스 소유 범위인지 검증

이 부분은 기능 미완성과 별개로 보안/권한 측면에서 우선순위가 높다.

### 3-5. 테스트 보완 필요

현재 확인된 테스트는 `PushNotificationService` 단위 테스트 수준이다.

- 확인 파일:
  - `src/test/java/com/freeline/domain/pushnotification/service/PushNotificationServiceTest.java`
- 검증하는 것:
  - FCM 토큰 저장 성공
  - `CALLED` 상태에서 발송 성공
  - 상태 불일치 시 예외 발생

하지만 아직 없는 테스트:

- `WaitingService.callNextWaiting()` 호출 시 알림까지 이어지는 통합 테스트
- Firebase 미설정 시 fallback 동작 테스트
- 토큰 다건 발송 테스트
- 토큰 없음/FCM 오류 발생 시 운영 정책 테스트

실제로 “호출 -> 사용자 푸시 도착” 플로우를 보장하려면 서비스 통합 테스트가 꼭 필요하다.

### 3-6. 코드에 남아 있는 TODO

이번 스캔 범위에서 직접 확인된 TODO는 `WaitingService` 쪽 SSE 갱신 관련 3건이다.

- `ENTERED -> EXITED` 이후 관리자 화면 SSE 갱신
- `REGISTERED -> ENTERED` 이후 관리자 이벤트 브로드캐스트 통합
- 관리자 취소 이후 프론트/이용중 목록 및 요약 통계 갱신

즉, 현재 `Waiting` 도메인도 상태 변경 후 후속 이벤트 전파가 아직 덜 붙어 있는 상태다.  
이 패턴을 보면 푸시 알림 미연동도 같은 계열의 “후속 이벤트 미연결” 작업으로 보는 것이 타당하다.

## 4. 실행 및 검증 결과

이번 작업에서 아래 명령으로 코드 상태를 직접 확인했다.

```bash
rg -n --hidden -S "notification|push|fcm|alarm|Firebase|FCM" src/main/java/com/freeline/domain
rg -n --hidden -S "PushNotificationService|sendNotification\(|FRONT_QUEUE_CALLED|WAITING_EXPIRED" src/main/java/com/freeline
./gradlew test --tests com.freeline.domain.pushnotification.service.PushNotificationServiceTest
```

실행 결과:

- 알림 관련 패키지와 클래스는 실제로 존재함을 확인
- `WaitingService.callNextWaiting()` 내부에 푸시 발송 호출이 없음을 확인
- `PushNotificationServiceTest`는 통과
  - 결과: `BUILD SUCCESSFUL`

단, 이번 검증은 **코드 스캔 + 단위 테스트 실행** 수준이다.  
실제 단말에 푸시가 도착하는 end-to-end 검증은 하지 않았다. 그 이유는 실디바이스 토큰, 실행 중 애플리케이션, 실제 Firebase 자격 증명과 네트워크 발송 조건이 함께 필요하기 때문이다.

## 5. 최종 결론

현재 Freeline 백엔드의 알림 시스템은 다음 상태로 판단된다.

- FCM 설정 코드, 토큰 저장 API, 푸시 발송 서비스는 이미 구현되어 있다.
- 따라서 알림 서브시스템 자체는 존재한다.
- 하지만 `WaitingService.callNextWaiting()`와 연결되어 있지 않아서, 관리자가 대기자를 `CALLED`로 바꿔도 현재 코드만으로는 사용자에게 자동 푸시가 가지 않는다.
- 즉, 지금 상태는 **“알림 시스템은 구현되어 있으나, Waiting 호출 플로우와는 아직 단절된 상태”**다.

가장 먼저 해야 할 일은 `callNextWaiting()` 이후 `FRONT_QUEUE_CALLED` 발송을 안전하게 연결하는 것이다.  
그 다음으로 만료/리마인드/퇴장 유도 알림의 실제 트리거를 구현하고, Firebase 설정 키와 권한 검증 로직을 정리해야 정상적인 운영 플로우가 완성된다.
