# answer69

## 1. 결론 요약

이번 레거시 로직을 코드 기준으로 추적한 결과, 현재 DB에 보였던 `status=COMPLETED`, `is_password_changed=true`, `last_login_at` 값은 "최초 로그인 후 비밀번호를 직접 바꿔서" 생긴 결과가 아니라, **메일 발송 시점에 이미 비밀번호 변경 완료 상태로 잘못 찍히는 구조** 때문에 발생했을 가능성이 매우 높다.

핵심 원인은 다음 두 가지다.

1. `POST /api/v1/auth/booth-admins/send-login-info` 내부에서 임시 비밀번호를 세팅할 때 `BoothAdmin.changePassword()`를 호출한다.
2. 그런데 이 메서드는 단순히 비밀번호만 바꾸는 것이 아니라, 동시에 `is_password_changed=true`, `status=COMPLETED`로 변경한다.

즉, 현재 구현은 도메인 모델 상 "메일 발송"과 "비밀번호 변경 완료"를 분리하지 못하고 있다. 그래서 메일 발송 직후여도 이미 완료 상태로 보일 수 있다.

추가로, 메일 발송 실패 시 예외를 던지지 않고 로그만 남기기 때문에, **실제 메일은 실패했는데 DB 상태는 이미 변경된 채 API는 성공 응답을 줄 수 있는 결함**도 확인되었다.

---

## 2. 관련 엔드포인트와 진입점

컨트롤러 기준 진입점은 아래 두 개다.

- `POST /api/v1/auth/booth-admins/send-login-info`
- `POST /api/v1/auth/login`

핵심 매핑:

```java
@PostMapping("/booth-admins/send-login-info")
public ResponseEntity<BaseResponse<Void>> sendBoothAdminLogins(...)

@PostMapping("/login")
public ResponseEntity<BaseResponse<LoginResDto>> login(...)
```

위 엔드포인트는 각각 `AuthService.sendBoothAdminLoginsBulk(...)`, `AuthService.login(...)`으로 연결된다.

---

## 3. 이메일 발송 로직 흐름 분석

### 3-1. Step-by-Step 호출 흐름

`POST /api/v1/auth/booth-admins/send-login-info` 호출 시 실제 흐름은 다음과 같다.

1. `AuthController.sendBoothAdminLogins(...)`가 호출된다.
2. 인증 객체에서 행사 관리자(`EVENT_ADMIN`)의 `userId`를 꺼낸다.
3. `authService.sendBoothAdminLoginsBulk(userId, request)`를 호출한다.
4. 서비스에서 먼저 행사 관리자 계정 존재 여부를 확인한다.
5. 요청으로 들어온 `boothAdminIds`를 기준으로 `boothAdminRepository.findAllById(...)`로 부스 관리자 목록을 조회한다.
6. 조회된 각 `BoothAdmin`마다 다음 작업을 반복한다.
   - 임시 비밀번호를 랜덤 생성
   - `passwordEncoder.encode(...)`로 해시
   - `admin.changePassword(...)` 호출
   - `admin.markAsMailed()` 호출
   - `sendLoginInfoEmail(...)`로 메일 발송
7. 메서드가 종료되면 `@Transactional` 트랜잭션 안에서 변경된 엔티티가 JPA dirty checking으로 반영된다.

핵심 서비스 코드는 아래와 같다.

```java
for (BoothAdmin admin : admins) {
    String rawPassword = createRandomPassword();
    admin.changePassword(passwordEncoder.encode(rawPassword));
    admin.markAsMailed();
    sendLoginInfoEmail(admin.getEmail(), admin.getLoginId(), rawPassword);
}
```

분석 포인트는 `changePassword()`와 `markAsMailed()`의 호출 순서다. 이름만 보면 "비밀번호만 바꾸고, 그 다음 메일 발송 상태로 바꾼다"처럼 보이지만, 실제 엔티티 메서드 정의를 보면 그렇지 않다.

### 3-2. 상태가 실제로 어떻게 바뀌는가

`BoothAdmin` 엔티티의 상태 전이 메서드는 다음과 같다.

```java
public void changePassword(String password) {
    this.password = password;
    this.passwordChanged = true;
    this.status = BoothAdminStatus.COMPLETED;
}

public void markAsMailed() {
    if (this.status == BoothAdminStatus.CREATED) {
        this.status = BoothAdminStatus.MAILED;
    }
}
```

이 구조 때문에 메일 발송 API는 실제로 아래 순서로 동작한다.

1. `changePassword()` 호출
2. 즉시 `is_password_changed = true`
3. 즉시 `status = COMPLETED`
4. 그 다음 `markAsMailed()` 호출
5. 하지만 현재 상태는 이미 `COMPLETED`이므로 `status == CREATED` 조건을 통과하지 못함
6. 결과적으로 `MAILED`로 바뀌지 않음

### 3-3. 질문 1에 대한 직접 답변

질문: 메일 발송 성공 후 `BoothAdmin.status`를 `MAILED` 등으로 정상 업데이트하고 있는가?

답변: **아니다. 현재 구현은 정상적으로 `MAILED`로 업데이트하지 못한다.**

이유:

- `sendBoothAdminLoginsBulk()`에서 `markAsMailed()`를 호출하긴 한다.
- 하지만 그 직전에 `changePassword()`가 `status=COMPLETED`로 바꿔 버린다.
- 따라서 `markAsMailed()`의 `if (status == CREATED)` 조건이 실패한다.
- 결과적으로 메일 발송 직후 상태는 `MAILED`가 아니라 `COMPLETED`로 남는다.

즉, 현재 DB에서 `COMPLETED`가 보인 것은 로그인 이후 정상 흐름의 결과라기보다, **메일 발송 로직 자체가 상태를 완료로 찍어버리는 버그성 구현**으로 해석하는 것이 맞다.

---

## 4. 상태(Status) 라이프사이클 관리 현황

### 4-1. 의도된 상태 모델

`BoothAdminStatus` enum은 아래 4단계를 전제로 만들어져 있다.

```java
CREATED
MAILED
LOGGED_IN
COMPLETED
```

주석 의미까지 해석하면 의도는 다음과 같다.

1. `CREATED`: 계정 생성
2. `MAILED`: 로그인 정보 메일 발송
3. `LOGGED_IN`: 최초 로그인
4. `COMPLETED`: 비밀번호 변경 완료

DDL도 같은 설계를 뒷받침한다.

- `status` 기본값: `CREATED`
- `last_login_at` 컬럼 존재
- `is_password_changed` 기본값: `FALSE`

즉, 테이블 구조 자체는 "최초 로그인"과 "비밀번호 변경 완료"를 분리해서 추적하려는 모델이다.

### 4-2. 로그인 시 상태/로그인 시각 갱신 여부

`POST /api/v1/auth/login`의 부스 관리자 로그인 흐름은 아래와 같다.

```java
var boothAdminOpt = boothAdminRepository.findByLoginId(identifier);
...
validatePassword(req.password(), boothAdmin.getPassword());
if (!boothAdmin.isActive()) {
    throw new AuthException(ErrorCode.ACCESS_DENIED);
}
boothAdmin.recordLogin();
return generateLoginResponse(...);
```

`recordLogin()`은 아래처럼 구현되어 있다.

```java
public void recordLogin() {
    this.lastLoginAt = LocalDateTime.now();
    if (this.status == BoothAdminStatus.CREATED || this.status == BoothAdminStatus.MAILED) {
        this.status = BoothAdminStatus.LOGGED_IN;
    }
}
```

따라서 질문 2에 대한 답은 다음과 같다.

- `last_login_at` 자동 업데이트 코드: **존재한다.**
- 로그인 시 `status`를 `LOGGED_IN`으로 변경하는 코드: **존재한다.**
- 단, 조건은 `CREATED` 또는 `MAILED`일 때만 적용된다.

여기서 중요한 해석이 있다.

- 정상적인 설계라면 메일 발송 후 `MAILED`
- 최초 로그인 시 `LOGGED_IN`
- 비밀번호 변경 완료 시 `COMPLETED`

가 되어야 한다.

하지만 현재 메일 발송 시점에 이미 `COMPLETED`가 되어 버리므로, 그 뒤 로그인 시 `recordLogin()`이 실행되더라도 `status`는 더 이상 `LOGGED_IN`으로 바뀌지 않는다. 조건문이 `CREATED`, `MAILED`만 허용하기 때문이다.

즉, 현재 로그인은 `last_login_at`만 갱신하고 상태는 그대로 `COMPLETED`에 머물 수 있다.

### 4-3. 비밀번호 변경 로직에서 `BoothAdmin` 상태를 바꾸는 코드 존재 여부

현재 인증 서비스에서 공개된 비밀번호 변경 API는 아래 하나다.

```java
@PatchMapping("/password")
public ResponseEntity<BaseResponse<Void>> changePassword(...)
```

그런데 서비스 구현을 보면 이 API는 `EventAdmin` 전용이다.

```java
public void changePassword(final Long userId, final ChangePasswordReqDto req) {
    EventAdmin eventAdmin = eventAdminRepository.findById(userId)...
    ...
    eventAdmin.changePassword(passwordEncoder.encode(req.newPassword()));
}
```

즉, 현재 코드베이스에는 **부스 관리자용 비밀번호 변경 API가 없다.**

그리고 `BoothAdmin.changePassword()`가 호출되는 위치를 추적하면 사실상 아래 한 곳만 중요하다.

- `sendBoothAdminLoginsBulk()` 내부 임시 비밀번호 세팅 시점

정리하면:

- 로그인 API는 `last_login_at`을 갱신한다.
- 로그인 API는 조건부로 `status=LOGGED_IN`을 만든다.
- 하지만 현재 메일 발송 단계에서 이미 `COMPLETED`가 되어 버려 그 조건이 무력화된다.
- 부스 관리자 본인이 최초 로그인 후 비밀번호를 바꾸는 별도 API는 현재 없다.

---

## 5. 현재 DB 상태가 왜 `COMPLETED`, `is_password_changed=true`로 보였는가

질문에서 관찰된 DB 상태는 오히려 현재 코드와 정확히 부합한다.

### 5-1. `is_password_changed=true`

이 값은 "사용자가 새 비밀번호를 직접 설정했다"는 의미가 아니라, 현재 구현에서는 **시스템이 메일 발송용 임시 비밀번호를 저장할 때도 무조건 `true`**가 된다.

원인 코드:

```java
public void changePassword(String password) {
    this.password = password;
    this.passwordChanged = true;
    this.status = BoothAdminStatus.COMPLETED;
}
```

즉, 지금의 `is_password_changed`는 실질적으로 "언젠가 비밀번호가 한 번 저장된 적 있음"에 가깝고, "최초 비밀번호 변경을 사용자가 완료했음"을 의미하지 못한다.

### 5-2. `status=COMPLETED`

위와 동일한 메서드에서 바로 `COMPLETED`가 세팅된다. 따라서 메일 발송 직후에도 `COMPLETED`가 될 수 있다.

### 5-3. `last_login_at`

이 값은 실제 로그인 성공 시 `recordLogin()`에서 찍힌다. 즉, 이 컬럼은 로그인 흔적 자체는 맞다.

다만 현재 구조에서는 다음처럼 해석해야 한다.

- 메일 발송 시점: 이미 `COMPLETED`, `is_password_changed=true`
- 실제 로그인 시점: `last_login_at`만 갱신
- 결과적으로 DB에서는 마치 "비밀번호 변경까지 완료한 사용자"처럼 보임

하지만 그 해석은 사실상 잘못된 것이다. 상태값이 비즈니스 의미를 잃어버렸기 때문이다.

---

## 6. 최초 로그인 시 비밀번호 변경 강제 로직 존재 여부

질문 3의 핵심은 "임시 비밀번호로 첫 로그인했을 때 시스템이 이를 감지하고, 일반 사용 흐름 대신 비밀번호 변경을 강제하느냐"이다.

결론부터 말하면, **현재 그런 강제 로직은 구현되어 있지 않다.**

근거는 다음과 같다.

1. 로그인 응답 `LoginResDto`에는 아래 필드만 있다.

```java
String accessToken,
String refreshToken,
Role role,
Long boothId
```

즉, `passwordChangeRequired`, `isFirstLogin`, `boothAdminStatus` 같은 제어용 필드가 없다.

2. 로그인 서비스 `AuthService.login()`은 비밀번호 검증 후 바로 `generateLoginResponse(...)`를 반환한다.
3. 반환 전에 "임시 비밀번호 로그인인지", "`is_password_changed=false`인지", "`status=MAILED`인지"를 판별하는 분기 자체가 없다.
4. 부스 관리자 전용 비밀번호 변경 API도 현재 없다.
5. `BoothAdminMeResDto`는 `status`, `lastLoginAt`는 내려주지만 `is_password_changed`는 내려주지 않는다.

따라서 현재 시스템은 첫 로그인 여부를 기준으로 비밀번호 변경을 강제할 수 있는 API 계약도, 서비스 분기도, 토큰 전략도 갖고 있지 않다.

---

## 7. 아키텍처 관점 진단: 어디를 고쳐야 하는가

### 7-1. 가장 먼저 고쳐야 할 도메인 모델

현재 가장 큰 문제는 `BoothAdmin.changePassword()`의 의미가 너무 넓다는 점이다.

지금 이 메서드는 서로 다른 두 행위를 하나로 섞고 있다.

1. 시스템이 임시 비밀번호를 발급해 저장하는 행위
2. 사용자가 직접 새 비밀번호를 정해서 최초 비밀번호 변경을 완료하는 행위

이 둘은 절대 같은 상태 전이를 만들면 안 된다.

권장 분리:

- `issueTemporaryPassword(encodedPassword)`
  - password 갱신
  - `passwordChanged=false`
  - `status=MAILED`
- `completePasswordChange(encodedPassword)`
  - password 갱신
  - `passwordChanged=true`
  - `status=COMPLETED`

즉, "메일 발송용 비밀번호 세팅"과 "사용자 주도 비밀번호 변경 완료"를 명시적으로 분리해야 한다.

### 7-2. 로그인 로직에 개입해야 하는 지점

최초 로그인 강제화는 `AuthService.login()`의 부스 관리자 분기에서 처리하는 것이 가장 자연스럽다.

현재 흐름:

1. 부스 관리자 조회
2. 비밀번호 검증
3. `recordLogin()`
4. JWT 발급

권장 흐름:

1. 부스 관리자 조회
2. 비밀번호 검증
3. 임시 비밀번호 상태인지 판단
4. 임시 비밀번호 상태면 일반 access/refresh token 발급 대신 "비밀번호 변경 전용 흐름"으로 분기
5. 비밀번호 변경 완료 후에만 정상 access/refresh token 발급

여기서 임시 비밀번호 상태 판별 기준은 최소한 아래 중 하나가 되어야 한다.

- `passwordChanged == false`
- `status == MAILED`

둘 중 하나만 쓰기보다, 상태와 불리언이 서로 모순되지 않도록 함께 맞추는 것이 안전하다.

### 7-3. 구현 방식 제안

현 구조에 가장 덜 침습적인 방식은 아래 둘 중 하나다.

#### 방식 A. 로그인 응답에 "비밀번호 변경 필요" 상태를 명시

예시 개념:

- 로그인 성공이지만 일반 토큰은 발급하지 않음
- 대신 `passwordChangeRequired=true`
- 또는 `nextAction=CHANGE_PASSWORD`
- 필요하면 짧은 TTL의 one-time token 발급

장점:

- 현재 `/api/v1/auth/login`을 유지하면서 프론트 분기 가능
- 사용자 경험을 비교적 쉽게 설계 가능

주의:

- 현재 `LoginResDto` 계약 변경 필요
- 프론트와 백엔드가 함께 맞춰야 함

#### 방식 B. 로그인 단계에서 전용 예외/상태 코드 반환

예시 개념:

- 임시 비밀번호 상태면 `409` 또는 `403` 계열의 도메인 에러 반환
- 에러 코드 예: `PASSWORD_CHANGE_REQUIRED`
- 프론트가 이 에러 코드를 받으면 비밀번호 변경 화면으로 강제 이동

장점:

- 계약이 비교적 명확함
- "정상 로그인 완료"와 "비밀번호 변경 필요"를 분리 가능

주의:

- 로그인 실패처럼 보일 수 있어 프론트 UX 정의가 중요함

### 7-4. 추천안

현재 구조에서는 **방식 A + 전용 비밀번호 변경 API 추가**를 추천한다.

이유:

1. 이미 `/api/v1/auth/login`이 모든 인증 진입점 역할을 하고 있으므로 분기 지점을 한 곳에 두는 것이 관리가 쉽다.
2. 예외 기반보다 응답 기반이 프론트 상태 전환을 설계하기 좋다.
3. 이후 감사 로그, 만료 정책, 1회용 토큰 정책을 붙이기 편하다.

추천 API 구조:

- `POST /api/v1/auth/login`
  - 정상 계정이면 기존과 동일하게 access/refresh token 발급
  - 임시 비밀번호 상태면 `passwordChangeRequired=true`와 `passwordChangeToken` 반환
- `PATCH /api/v1/auth/booth-admins/password/initial`
  - `passwordChangeToken` 또는 제한된 인증 문맥으로 호출
  - 성공 시 `completePasswordChange(...)`
  - 그 후 정상 JWT 재발급 또는 재로그인 유도

### 7-5. 왜 로그인 직후 바로 일반 토큰을 주면 안 되는가

현재 부스 관리자 전용 API는 JWT만 있으면 접근 가능한 것들이 있다. 만약 임시 비밀번호 상태에서도 일반 access token을 그대로 주면, 프론트가 실수하거나 우회될 경우 비밀번호 변경 전에 보호 리소스 접근이 가능해질 수 있다.

따라서 최초 로그인 강제화가 목적이라면 아래 중 하나는 반드시 필요하다.

- 일반 access token을 발급하지 않는다.
- 또는 "비밀번호 변경 전용 권한"만 담긴 제한 토큰을 따로 발급한다.

실무적으로는 두 번째가 더 유연하지만, 현재 프로젝트 복잡도를 고려하면 먼저 "일반 토큰 미발급 + 비밀번호 변경 전용 토큰" 정도가 적절하다.

---

## 8. 추가로 발견한 결함: 메일 발송 실패와 DB 상태 불일치 가능성

`sendLoginInfoEmail(...)`은 메일 발송 실패 시 예외를 다시 던지지 않는다.

```java
private void sendLoginInfoEmail(...) {
    try {
        mailSender.send(message);
    } catch (Exception e) {
        log.error(...);
    }
}
```

반면 이메일 인증 코드 발송 로직은 실패 시 예외를 던지고 Redis 데이터를 롤백한다.

```java
try {
    mailSender.send(message);
} catch (Exception e) {
    redisTemplate.delete(key);
    throw new AuthException(ErrorCode.EMAIL_SEND_FAILED);
}
```

즉, 부스 관리자 로그인 정보 메일 발송은 아래 위험이 있다.

1. 임시 비밀번호 저장
2. 상태 변경
3. 메일 발송 실패
4. 예외 미전파
5. API는 성공처럼 끝남

이 경우 운영에서는 "메일은 못 받았는데 계정 상태만 바뀐 사용자"가 생길 수 있다. 최초 로그인 비밀번호 변경 강제화 이전에라도, 이 부분은 반드시 정리해야 한다.

---

## 9. 권장 리팩토링 순서

다음 순서로 가는 것이 안전하다.

1. `BoothAdmin` 엔티티 메서드 분리
   - 임시 비밀번호 발급용
   - 최초 비밀번호 변경 완료용

2. `sendBoothAdminLoginsBulk()` 수정
   - `changePassword()` 재사용 금지
   - 메일 발송 성공 시점과 상태 반영 시점을 재설계
   - 최소한 실패 시 예외 전파

3. `AuthService.login()` 부스 관리자 분기 수정
   - `passwordChanged == false` 또는 `status == MAILED`면 일반 로그인 완료 처리 금지
   - 비밀번호 변경 필요 응답으로 분기

4. 부스 관리자 최초 비밀번호 변경 API 추가
   - 성공 시 `status=COMPLETED`
   - `is_password_changed=true`
   - 필요 시 `last_login_at`과 별개로 `password_changed_at`까지 고려 가능

5. 테스트 보강
   - 메일 발송 후 `status=MAILED`인지
   - 메일 발송 후 `is_password_changed=false`인지
   - 최초 로그인 시 일반 토큰이 아닌 변경 유도 응답이 내려가는지
   - 최초 비밀번호 변경 완료 후에만 정상 JWT가 발급되는지

---

## 10. 이번 분석의 최종 답변

### 질문 1. 메일 발송 로직은 `MAILED`로 정상 갱신되는가?

아니다. 현재 구현은 `admin.changePassword()`가 먼저 실행되면서 `status=COMPLETED`, `is_password_changed=true`가 먼저 세팅된다. 그 뒤 `markAsMailed()`가 실행되어도 조건이 맞지 않아 `MAILED`로 바뀌지 않는다.

### 질문 2. 로그인/비밀번호 변경 로직에서 `status`, `last_login_at`이 자동 갱신되는가?

- `last_login_at`: 로그인 성공 시 `recordLogin()`에서 자동 갱신된다.
- `status`: 로그인 시 현재 상태가 `CREATED` 또는 `MAILED`면 `LOGGED_IN`으로 바뀐다.
- 그러나 현재는 메일 발송 단계에서 이미 `COMPLETED`가 되어 버리므로, 이 상태 전이는 사실상 제대로 작동하지 않는다.
- 부스 관리자 전용 비밀번호 변경 API는 현재 존재하지 않는다.

### 질문 3. 최초 로그인 시 비밀번호 변경 강제 로직이 구현되어 있는가?

구현되어 있지 않다. 로그인 응답에는 관련 플래그가 없고, 로그인 서비스에도 해당 분기가 없으며, 부스 관리자 전용 최초 비밀번호 변경 API도 없다.

### 아키텍처 조언

가장 적절한 개입 지점은 `AuthService.login()`의 부스 관리자 분기다. 여기서 임시 비밀번호 상태를 감지해 일반 JWT 발급 대신 비밀번호 변경 전용 흐름으로 보내야 한다. 전제 조건으로는 `BoothAdmin`의 상태 전이 메서드를 먼저 분리하여, 메일 발송과 비밀번호 변경 완료를 서로 다른 도메인 행위로 모델링해야 한다.

---

## 11. 확인 및 실행 내역

이번 분석에서 다음을 직접 확인했다.

- `AuthController`, `AuthService`, `BoothAdmin`, `BoothAdminStatus`, `BoothAdminRepository`, DDL, DTO, Converter 코드 추적
- `./gradlew test --tests com.freeline.domain.auth.service.AuthServiceTest` 실행

테스트는 통과했지만, 현재 테스트는 아래 사항을 검증하지 않는다.

- 메일 발송 후 `status` 값이 올바른지
- 메일 발송 후 `is_password_changed`가 잘못 바뀌지 않는지
- 최초 로그인 비밀번호 변경 강제 흐름이 있는지

따라서 이번 이슈는 "테스트가 없는 상태에서 숨어 있던 설계 결함"으로 보는 것이 정확하다.
