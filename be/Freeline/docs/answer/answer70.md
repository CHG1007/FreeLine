# answer70

## 1. 작업 개요

이번 작업에서는 Answer 69에서 식별한 두 가지 구조적 문제를 실제 코드로 수정했다.

1. `임시 비밀번호 발급`과 `실제 비밀번호 변경 완료`가 같은 엔티티 메서드로 처리되던 문제
2. 부스 관리자 최초 로그인 시 비밀번호 변경 강제 흐름이 없던 문제

구현은 `예외 기반 강제 흐름`으로 선택했다. 즉, 부스 관리자가 임시 비밀번호 상태로 `POST /api/v1/auth/login`을 호출하면 일반 JWT를 발급하지 않고 `AuthException(ErrorCode.PASSWORD_CHANGE_REQUIRED)`를 반환한다. 프론트엔드는 이 에러를 감지해 신규 API `PATCH /api/v1/auth/booth-admins/password/initial`로 유도하면 된다.

이 방식은 기존 `LoginResDto` 계약을 크게 흔들지 않으면서도, 최초 로그인과 정상 로그인 완료를 명확하게 분리할 수 있다는 장점이 있다.

---

## 2. 변경 사항 요약

### 2-1. `BoothAdmin` 도메인 로직 분리

기존에는 `changePassword()`가 아래 두 의미를 동시에 처리하고 있었다.

- 임시 비밀번호 저장
- 최종 비밀번호 변경 완료

그래서 메일 발송 시점에 이미 `is_password_changed=true`, `status=COMPLETED`가 찍히는 문제가 있었다.

이번에 아래 두 메서드로 분리했다.

```java
public void setTemporaryPassword(@Nonnull final String encodedPassword) {
    this.password = encodedPassword;
    this.passwordChanged = false;
    this.status = BoothAdminStatus.MAILED;
}

public void completePasswordChange(@Nonnull final String encodedPassword) {
    this.password = encodedPassword;
    this.passwordChanged = true;
    this.status = BoothAdminStatus.COMPLETED;
}
```

적용 효과:

- 메일 발송 직후 상태는 `MAILED`
- 최초 비밀번호 변경 완료 후 상태는 `COMPLETED`
- `is_password_changed`의 의미가 비즈니스적으로 다시 맞춰짐

---

## 3. 핵심 코드 변경

### 3-1. `BoothAdmin.java`

핵심 수정 내용:

- `changePassword()` 제거
- `markAsMailed()` 제거
- `setTemporaryPassword()` 추가
- `completePasswordChange()` 추가

핵심 스니펫:

```java
public void setTemporaryPassword(@Nonnull final String encodedPassword) {
    this.password = encodedPassword;
    this.passwordChanged = false;
    this.status = BoothAdminStatus.MAILED;
}

public void completePasswordChange(@Nonnull final String encodedPassword) {
    this.password = encodedPassword;
    this.passwordChanged = true;
    this.status = BoothAdminStatus.COMPLETED;
}
```

`recordLogin()`은 유지했다. 다만 이제 최초 로그인 사용자는 로그인 단계에서 예외로 차단되므로, 임시 비밀번호 사용자에게 `last_login_at`이나 정상 로그인 토큰이 먼저 찍히는 일은 발생하지 않는다.

### 3-2. `AuthService.java`

#### A. 메일 발송 로직 리팩토링

기존:

```java
admin.changePassword(passwordEncoder.encode(rawPassword));
admin.markAsMailed();
sendLoginInfoEmail(...);
```

변경 후:

```java
admin.setTemporaryPassword(Objects.requireNonNull(passwordEncoder.encode(rawPassword)));
sendLoginInfoEmail(admin.getEmail(), admin.getLoginId(), rawPassword);
```

효과:

- 임시 비밀번호 발급 시 `passwordChanged=false`
- 상태는 바로 `MAILED`
- 더 이상 메일 발송 단계에서 `COMPLETED`가 되지 않음

#### B. 메일 발송 실패 시 트랜잭션 롤백 보장

기존 `sendLoginInfoEmail()`은 실패 시 로그만 남기고 끝났다.

변경 후:

```java
private void sendLoginInfoEmail(final String email, final String loginId, final String password) {
    try {
        ...
        mailSender.send(message);
        log.info("[Auth] Login info sent to: {}", email);
    } catch (Exception e) {
        log.error("[Auth] Failed to send login info to: {}", email, e);
        throw new AuthException(ErrorCode.EMAIL_SEND_FAILED);
    }
}
```

이제 메일 전송 실패 시 `RuntimeException` 계열인 `AuthException`이 발생하므로, `@Transactional`이 걸린 `sendBoothAdminLoginsBulk()` 전체가 롤백된다.

즉, 더 이상 “DB는 바뀌었는데 메일은 실패” 상태가 정상 성공처럼 끝나지 않는다.

#### C. 최초 로그인 방어 로직 추가

부스 관리자 로그인 분기에 아래 예외 분기를 추가했다.

```java
validatePassword(req.password(), boothAdmin.getPassword());
if (!boothAdmin.isActive()) {
    throw new AuthException(ErrorCode.ACCESS_DENIED);
}
if (!boothAdmin.isPasswordChanged()) {
    throw new AuthException(ErrorCode.PASSWORD_CHANGE_REQUIRED);
}
boothAdmin.recordLogin();
return generateLoginResponse(...);
```

의미:

- 임시 비밀번호 상태(`is_password_changed=false`)에서는 일반 로그인 완료를 허용하지 않음
- AccessToken / RefreshToken 미발급
- 프론트는 `PASSWORD_CHANGE_REQUIRED`를 보고 비밀번호 변경 화면으로 즉시 이동 가능

### 3-3. 신규 API 추가

신규 엔드포인트:

```java
@PatchMapping("/booth-admins/password/initial")
public ResponseEntity<BaseResponse<Void>> changeInitialBoothAdminPassword(
        @Valid @RequestBody final BoothAdminInitialPasswordChangeReqDto request
) {
    authService.changeBoothAdminInitialPassword(request);
    return ResponseUtils.ok(null);
}
```

신규 Request DTO:

```java
@Builder
public record BoothAdminInitialPasswordChangeReqDto(
        @NotBlank String loginId,
        @NotBlank String oldPassword,
        @NotBlank String newPassword
) {
}
```

서비스 로직:

```java
@Transactional
public void changeBoothAdminInitialPassword(final BoothAdminInitialPasswordChangeReqDto req) {
    final BoothAdmin boothAdmin = boothAdminRepository.findByLoginId(req.loginId())
            .orElseThrow(() -> new AuthException(ErrorCode.USER_NOT_FOUND));

    validatePassword(req.oldPassword(), boothAdmin.getPassword());
    if (!boothAdmin.isActive()) {
        throw new AuthException(ErrorCode.ACCESS_DENIED);
    }
    if (boothAdmin.isPasswordChanged()) {
        throw new AuthException(ErrorCode.PASSWORD_CHANGE_NOT_REQUIRED);
    }

    boothAdmin.completePasswordChange(Objects.requireNonNull(passwordEncoder.encode(req.newPassword())));
}
```

검증 포인트:

- `loginId` 기준 계정 조회
- 현재 저장된 임시 비밀번호와 `oldPassword` 일치 여부 확인
- 비활성 계정 차단
- 이미 비밀번호 변경이 끝난 계정이면 중복 초기 변경 차단
- 성공 시 `completePasswordChange()` 호출

### 3-4. `ErrorCode` 추가

최초 로그인 강제 흐름을 명확히 구분하기 위해 아래 코드를 추가했다.

```java
PASSWORD_CHANGE_REQUIRED(HttpStatus.FORBIDDEN, "U-013", "최초 로그인 후 비밀번호 변경이 필요합니다."),
PASSWORD_CHANGE_NOT_REQUIRED(HttpStatus.BAD_REQUEST, "U-014", "이미 비밀번호 변경이 완료된 계정입니다."),
```

의미:

- `PASSWORD_CHANGE_REQUIRED`
  - 로그인은 맞았지만 정상 세션 발급 전에 비밀번호 변경이 필요함
- `PASSWORD_CHANGE_NOT_REQUIRED`
  - 이미 변경 완료된 계정이 초기 변경 API를 다시 호출함

### 3-5. 보안 설정 수정

신규 초기 비밀번호 변경 API는 로그인 전 호출해야 하므로, 인증 예외 경로에 추가했다.

수정 위치:

- `SecurityConfig`
- `JwtAuthenticationFilter`

추가 경로:

```java
"/api/v1/auth/booth-admins/password/initial"
```

이 작업을 하지 않으면 최초 로그인 단계에서 JWT가 없기 때문에 API 호출이 불가능해진다.

---

## 4. 프론트엔드 연동 흐름

아래 흐름으로 연동하면 된다.

### 최초 로그인 및 비밀번호 변경 흐름

```md
1. 부스 관리자가 메일로 받은 `loginId` + 임시 비밀번호로 `POST /api/v1/auth/login` 호출
2. 백엔드가 비밀번호는 맞지만 `is_password_changed=false`이면 `PASSWORD_CHANGE_REQUIRED` 에러 반환
3. 프론트는 이 에러 코드를 감지해 비밀번호 변경 화면으로 이동
4. 프론트는 `PATCH /api/v1/auth/booth-admins/password/initial` 호출
   - body: `loginId`, `oldPassword`, `newPassword`
5. 백엔드는 임시 비밀번호 검증 후 `completePasswordChange()` 수행
   - `is_password_changed=true`
   - `status=COMPLETED`
6. 프론트는 성공 후 다시 `POST /api/v1/auth/login` 호출
7. 이제 정상 로그인으로 처리되어 AccessToken / RefreshToken 발급
```

프론트 구현 팁:

- 로그인 실패 메시지 문자열로 분기하지 말고 `error.status == "PASSWORD_CHANGE_REQUIRED"` 기준으로 분기하는 것이 안전하다.
- 초기 비밀번호 변경 성공 후에는 자동으로 다시 로그인시키거나, 로그인 화면으로 복귀시키는 방식 둘 다 가능하다.

---

## 5. 주요 파일별 반영 내용

### 수정 파일

- `src/main/java/com/freeline/domain/auth/entity/BoothAdmin.java`
- `src/main/java/com/freeline/domain/auth/service/AuthService.java`
- `src/main/java/com/freeline/domain/auth/controller/AuthController.java`
- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/main/java/com/freeline/common/config/SecurityConfig.java`
- `src/main/java/com/freeline/common/security/JwtAuthenticationFilter.java`
- `src/test/java/com/freeline/domain/auth/service/AuthServiceTest.java`

### 신규 파일

- `src/main/java/com/freeline/domain/auth/dto/request/BoothAdminInitialPasswordChangeReqDto.java`

---

## 6. 검증 결과

실행한 검증은 아래와 같다.

### 성공

- `./gradlew checkstyleMain checkstyleTest --console=plain`
- `./gradlew compileJava --console=plain`

즉, 이번에 수정한 메인 소스는 적어도 아래 기준은 통과했다.

- 체크스타일 규칙
- 메인 소스 컴파일

### 실패

- `./gradlew test --tests com.freeline.domain.auth.service.AuthServiceTest --console=plain`

실패 원인:

- 이번 변경 로직 자체의 컴파일 에러가 아니라, 현재 저장소 전체 `compileTestJava` 단계에서 다수의 기존 테스트 파일이 메인 패키지를 참조하지 못하는 문제로 실패했다.
- 에러는 `AuthServiceTest` 하나만이 아니라 `BoothAccessServiceTest`, `BoothCsvUploadServiceTest` 등 여러 기존 테스트에서도 동시에 발생했다.

따라서 이번 작업에 대해 확정적으로 말할 수 있는 범위는 다음과 같다.

- 메인 코드 수정은 완료되었고 컴파일된다.
- 체크스타일도 통과한다.
- 다만 저장소 전체 테스트 컴파일 환경 문제 때문에 자동 테스트까지는 끝까지 검증하지 못했다.

---

## 7. 결과 해석

이번 구현으로 다음 문제가 실제로 해소되었다.

1. 메일 발송 시 `status=COMPLETED`, `is_password_changed=true`가 잘못 찍히던 문제 해결
2. 메일 발송 실패 시 DB만 바뀌는 문제 해결
3. 최초 로그인 사용자가 일반 JWT를 바로 받던 문제 해결
4. 최초 비밀번호 변경을 처리할 공식 API 부재 해결

현재 구조에서 기대되는 상태 흐름은 이제 아래와 같다.

- 계정 생성: `CREATED`
- 로그인 정보 메일 발송: `MAILED`, `is_password_changed=false`
- 초기 비밀번호 변경 완료: `COMPLETED`, `is_password_changed=true`
- 이후 정상 로그인: JWT 발급, `last_login_at` 갱신

즉, 이전처럼 메일 발송 직후 `COMPLETED`로 보이는 비정상 상태 전이는 더 이상 발생하지 않도록 정리되었다.
