# answer71

## 1. 작업 개요

`docs/prompt/prompt71.md`의 요구사항에 따라 아래 두 가지를 실제 코드로 반영했다.

1. 부스 관리자 최초 로그인 시 더 이상 `403 PASSWORD_CHANGE_REQUIRED` 예외로 바로 끊지 않고, `POST /api/v1/auth/login`의 정상 응답(`200 OK`) 안에 `isPasswordChangeRequired`, `company`, `boothName`을 담아 프론트가 모달을 띄울 수 있도록 변경
2. 행사 주최자(`EVENT_ADMIN`)가 자기 행사에 속한 부스 관리자만 개별 삭제할 수 있는 `DELETE /api/v1/auth/booth-admins/{adminId}` API 추가

이번 작업에서는 최초 로그인 강제 흐름을 `예외 기반`이 아니라 `정상 응답 기반`으로 재설계했다.

선택 이유는 명확하다.

- 로그인 ID/비밀번호 자체는 맞기 때문에 인증 시도는 성공으로 볼 수 있다.
- 다만 세션 발급만 보류하고 추가 행동(초기 비밀번호 변경)이 필요하다는 상태를 내려주는 것이 프론트 UX에 더 유리하다.
- 에러 응답에 데이터를 억지로 끼워 넣는 방식보다 `LoginResDto` 계약을 확장하는 방식이 프론트에서 처리하기 쉽다.

즉, 이제 최초 로그인 계정은 `실패`가 아니라 `비밀번호 변경 필요 상태의 로그인 응답`을 받는다.

---

## 2. 변경 파일

이번 작업에서 실제 변경된 파일은 아래와 같다.

- `src/main/java/com/freeline/domain/auth/dto/response/LoginResDto.java`
- `src/main/java/com/freeline/domain/auth/converter/AuthConverter.java`
- `src/main/java/com/freeline/domain/auth/service/AuthService.java`
- `src/main/java/com/freeline/domain/auth/controller/AuthController.java`
- `src/test/java/com/freeline/domain/auth/service/AuthServiceTest.java`

추가로, 이번 요구사항은 `DTO 확장 방식`으로 해결했기 때문에 `AuthException`이나 `ErrorCode`는 수정하지 않았다.

---

## 3. 로그인 응답 구조 개선

### 3-1. `LoginResDto` 확장

최초 로그인 분기에서 프론트가 필요한 정보를 받을 수 있도록 `LoginResDto`에 아래 필드를 추가했다.

```java
@Builder
public record LoginResDto(
        String accessToken,
        String refreshToken,
        Role role,
        Long boothId,
        boolean isPasswordChangeRequired,
        String company,
        String boothName
) {
}
```

핵심 의미는 다음과 같다.

- `isPasswordChangeRequired = false`
  - 일반 로그인 완료
  - 기존처럼 AccessToken / RefreshToken 발급
- `isPasswordChangeRequired = true`
  - 로그인 자격 증명은 맞지만 최초 비밀번호 변경이 아직 필요
  - 토큰은 발급하지 않음
  - 대신 `company`, `boothName`, `boothId`를 함께 내려줌

### 3-2. `AuthConverter` 분리

일반 로그인 응답과 최초 로그인 강제 응답을 분리하기 위해 `AuthConverter`에 전용 변환 메서드를 추가했다.

```java
public LoginResDto toLoginResDto(
        final String accessToken,
        final String refreshToken,
        final Role role,
        final Long boothId
) {
    return LoginResDto.builder()
            .accessToken(accessToken)
            .refreshToken(refreshToken)
            .role(role)
            .boothId(boothId)
            .isPasswordChangeRequired(false)
            .company(null)
            .boothName(null)
            .build();
}

public LoginResDto toPasswordChangeRequiredLoginResDto(
        final Role role,
        final Long boothId,
        final String company,
        final String boothName
) {
    return LoginResDto.builder()
            .accessToken(null)
            .refreshToken(null)
            .role(role)
            .boothId(boothId)
            .isPasswordChangeRequired(true)
            .company(company)
            .boothName(boothName)
            .build();
}
```

이렇게 분리해 두면 이후 프론트 요구사항이 조금 더 늘어나더라도 로그인 성공 응답과 초기 변경 요구 응답을 독립적으로 다룰 수 있다.

### 3-3. `AuthService.login` 수정

기존에는 아래 분기에서 바로 `AuthException(ErrorCode.PASSWORD_CHANGE_REQUIRED)`를 던졌다.

```java
if (!boothAdmin.isPasswordChanged()) {
    throw new AuthException(ErrorCode.PASSWORD_CHANGE_REQUIRED);
}
```

이를 다음과 같이 변경했다.

```java
if (!boothAdmin.isPasswordChanged()) {
    return buildPasswordChangeRequiredResponse(boothAdmin);
}
```

그리고 `buildPasswordChangeRequiredResponse()`에서 부스 정보까지 조회해서 응답을 완성하도록 구현했다.

```java
private LoginResDto buildPasswordChangeRequiredResponse(final BoothAdmin boothAdmin) {
    final Booth booth = boothRepository.findById(boothAdmin.getBoothId())
            .orElseThrow(() -> new AuthException(ErrorCode.BOOTH_NOT_FOUND));

    log.info(
            "[Auth] Booth admin password change required {boothAdminId: {}, boothId: {}}",
            boothAdmin.getId(),
            boothAdmin.getBoothId()
    );

    return authConverter.toPasswordChangeRequiredLoginResDto(
            Role.BOOTH_ADMIN,
            boothAdmin.getBoothId(),
            boothAdmin.getCompany(),
            booth.getName()
    );
}
```

적용 효과는 다음과 같다.

- 최초 로그인 계정은 더 이상 에러 응답으로 튕기지 않는다.
- 프론트는 `company`, `boothName`을 즉시 사용할 수 있다.
- 토큰은 여전히 발급되지 않으므로 보안 요구사항은 유지된다.
- `recordLogin()`도 호출되지 않으므로 `lastLoginAt`이 잘못 찍히지 않는다.

---

## 4. 부스 관리자 개별 삭제 API 추가

### 4-1. `AuthController` 엔드포인트 추가

요구사항대로 아래 엔드포인트를 추가했다.

```java
@Operation(summary = "부스 관리자 계정 삭제")
@DeleteMapping("/booth-admins/{adminId}")
@PreAuthorize("hasRole('EVENT_ADMIN')")
public ResponseEntity<BaseResponse<Void>> deleteBoothAdmin(
        final Authentication authentication,
        @PathVariable final Long adminId
) {
    final Long userId = Long.parseLong(authentication.getName());
    authService.deleteBoothAdmin(userId, adminId);
    return ResponseUtils.ok(null);
}
```

경로:

- `DELETE /api/v1/auth/booth-admins/{adminId}`

권한:

- `EVENT_ADMIN`

### 4-2. `AuthService.deleteBoothAdmin` 구현

서비스에서는 단순 삭제가 아니라 반드시 `행사 소속 검증`을 수행하도록 구현했다.

```java
@Transactional
public void deleteBoothAdmin(final Long eventAdminId, final Long adminId) {
    final BoothAdmin boothAdmin = boothAdminRepository.findById(adminId)
            .orElseThrow(() -> new AuthException(ErrorCode.USER_NOT_FOUND));
    final Booth booth = boothRepository.findById(boothAdmin.getBoothId())
            .orElseThrow(() -> new AuthException(ErrorCode.BOOTH_NOT_FOUND));

    validateEventOwnership(eventAdminId, booth.getEventId());

    redisTemplate.delete(buildRefreshKey(boothAdmin.getId(), Role.BOOTH_ADMIN));
    boothAdminRepository.delete(boothAdmin);

    log.info(
            "[Auth] Booth admin deleted {eventAdminId: {}, boothAdminId: {}, boothId: {}}",
            eventAdminId,
            boothAdmin.getId(),
            boothAdmin.getBoothId()
    );
}
```

보안 포인트는 다음과 같다.

- `adminId`로 부스 관리자 계정을 조회
- 해당 계정의 `boothId`로 실제 부스를 조회
- 그 부스의 `eventId`를 기준으로 `validateEventOwnership(eventAdminId, booth.getEventId())` 수행
- 호출한 행사 주최자의 행사와 일치할 때만 삭제 허용
- 삭제 시 해당 부스 관리자의 refresh token 키도 함께 제거

즉, 다른 행사에 속한 부스 관리자 계정을 삭제하려고 하면 `ACCESS_DENIED`로 차단된다.

---

## 5. 프론트엔드 연동을 위한 변경된 로그인 응답 구조

프론트엔드는 이제 `POST /api/v1/auth/login` 응답을 아래 두 케이스로 처리하면 된다.

### 5-1. 일반 로그인 성공

```json
{
  "success": true,
  "message": "성공적으로 처리되었습니다.",
  "data": {
    "accessToken": "jwt-access-token",
    "refreshToken": "jwt-refresh-token",
    "role": "BOOTH_ADMIN",
    "boothId": 9,
    "isPasswordChangeRequired": false,
    "company": null,
    "boothName": null
  },
  "error": null,
  "timestamp": "2026-03-26 14:10:00"
}
```

### 5-2. 최초 로그인: 비밀번호 변경 필요

```json
{
  "success": true,
  "message": "성공적으로 처리되었습니다.",
  "data": {
    "accessToken": null,
    "refreshToken": null,
    "role": "BOOTH_ADMIN",
    "boothId": 9,
    "isPasswordChangeRequired": true,
    "company": "Freeline",
    "boothName": "Freeline Booth"
  },
  "error": null,
  "timestamp": "2026-03-26 14:10:00"
}
```

### 5-3. 프론트 처리 가이드

프론트에서는 아래처럼 분기하면 된다.

1. `success == true`이고 `data.isPasswordChangeRequired == true`인지 확인
2. `true`이면 토큰 저장 없이 최초 비밀번호 변경 모달 또는 화면으로 이동
3. 모달 문구는 `data.company` 또는 `data.boothName`을 사용해 구성
4. 초기 비밀번호 변경 API 성공 후 다시 `/api/v1/auth/login` 호출
5. 이때 `isPasswordChangeRequired == false`가 오면 정상 로그인 완료로 처리

권장 문구 예시:

- `"Freeline(Freeline Booth) 부스 관리자님이 맞으신가요?"`
- 또는 `company` 우선, 없으면 `boothName` fallback

핵심은 이제 프론트가 사용자가 입력한 `loginId`를 화면에 그대로 노출하지 않아도 된다는 점이다.

---

## 6. 테스트 보강

`AuthServiceTest`에 아래 검증을 추가/수정했다.

### 6-1. 최초 로그인 응답 테스트

기존:

- `PASSWORD_CHANGE_REQUIRED` 예외 발생 기대

변경 후:

- `LoginResDto` 정상 반환 기대
- `isPasswordChangeRequired == true`
- `company == "Freeline"`
- `boothName == "Freeline Booth"`
- `accessToken == null`
- `refreshToken == null`
- `jwtProvider.createToken()` 미호출

### 6-2. 삭제 API 서비스 로직 테스트

추가한 테스트:

- 같은 행사 소속 부스 관리자 삭제 성공
- 다른 행사 소속 부스 관리자 삭제 시 `ACCESS_DENIED`

이 테스트로 요구사항의 핵심 보안 조건까지 같이 검증했다.

---

## 7. 실행 검증 결과

실제 실행한 검증 명령은 다음과 같다.

```bash
.\gradlew.bat checkstyleMain checkstyleTest --console=plain
.\gradlew.bat test --tests "com.freeline.domain.auth.service.AuthServiceTest" --console=plain
```

실행 결과:

- `checkstyleMain` 통과
- `checkstyleTest` 통과
- `AuthServiceTest` 통과

즉, 이번에 수정한 로그인 응답 확장과 삭제 로직은 적어도 스타일 규칙과 단위 테스트 기준에서는 정상 동작함을 확인했다.

---

## 8. 최종 정리

이번 작업으로 해결된 문제는 아래와 같다.

1. 최초 로그인 시 프론트가 `company` / `boothName`을 받지 못하던 문제 해결
2. 사용자가 입력한 `loginId`를 그대로 노출해야 했던 UX 문제 해결
3. 행사 주최자가 CSV 업로드 후 잘못 등록된 부스 관리자 계정을 개별 삭제할 수 없는 문제 해결
4. 삭제 시 다른 행사 소속 계정을 건드릴 수 없도록 소속 검증 로직까지 반영

결론적으로 현재 백엔드는 아래처럼 동작한다.

- 최초 로그인 부스 관리자: `200 OK` + `isPasswordChangeRequired=true` + `company`/`boothName` 반환
- 정상 로그인 부스 관리자: 기존처럼 토큰 발급
- 행사 주최자: 자기 행사 소속 부스 관리자만 `DELETE /api/v1/auth/booth-admins/{adminId}`로 삭제 가능

MVP 연동 기준에서 프론트가 바로 붙을 수 있는 상태로 정리되었다.
