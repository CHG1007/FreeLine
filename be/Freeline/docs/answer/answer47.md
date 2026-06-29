# prompt47 실행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt47.md` 요구사항에 맞춰 기존 `TestAccountController`를 단순화했다.

이번 작업의 목적은 다음 두 가지다.

1. 배포 서버에서도 404/401 없이 테스트용 EventAdmin 계정을 만들 수 있게 시딩 API를 단순화
2. 프론트(`C:\SSAFY\Project\semester2_01\fe\freeline-super`)의 로그인 호출이 현재 백엔드 로그인 스펙과 맞는지 확인하고 필요한 최소 수정 반영

## 2. 백엔드 변경 사항

### 2-1. `TestAccountController` 단순화

기존 컨트롤러에는 아래 요소가 있었다.

- `@Profile("local")`
- BoothAdmin 생성 로직
- `BoothAdminRepository`, `BoothRepository` 의존성
- `GET /api/test/seed-accounts`

이를 모두 제거하고 아래 형태로 교체했다.

- 프로필 제한 제거
- EventAdmin만 생성
- `GET /api/test/seed-admin`
- `eventAdminRepository.existsByEmail("admin@test.com")` 기반 멱등 처리
- `PasswordEncoder`로 `1234` 암호화 저장

### 2-2. 배포 환경 접근 허용

컨트롤러에서 `@Profile("local")`을 제거하는 것만으로는 충분하지 않았다.  
현재 `SecurityConfig`는 화이트리스트 외 모든 요청에 인증을 요구하고 있었기 때문이다.

그래서 아래 경로를 `permitAll()`에 추가했다.

- `/api/test/seed-admin`

이렇게 해야 프론트엔드 팀이 로그인 전 상태에서도 시딩 API를 호출할 수 있다.

## 3. 프론트 로그인 연동 확인 결과

프론트 `freeline-super` 로그인 코드를 확인한 결과, 그대로는 정상 로그인 호출이 되지 않는 문제가 있었다.

### 3-1. 요청 바디 필드명 불일치

- 프론트 기존 요청:
  - `{ email, password }`
- 백엔드 `LoginReqDto`:
  - `id`
  - `password`

즉, 백엔드 로그인 API는 이메일 로그인이라도 필드명이 `email`이 아니라 `id`를 요구한다.  
따라서 프론트가 기존처럼 `{ email, password }`를 보내면 정상 바인딩되지 않는다.

그래서 프론트 로그인 페이지를 아래처럼 수정했다.

- `authApi.login({ id: email, password })`

### 3-2. 응답 토큰 파싱 구조 불일치

백엔드는 공통 응답 래퍼 `BaseResponse<T>` 구조를 사용한다.

즉 로그인 응답 토큰은 다음 위치에 들어간다.

- `response.data.data.accessToken`

그런데 프론트 기존 코드는 아래처럼 읽고 있었다.

- `response.data?.accessToken`
- `response.data?.token`

이 구조로는 백엔드 응답에서 토큰을 꺼내지 못한다.  
그래서 아래처럼 수정했다.

- `response.data?.data?.accessToken || response.data?.accessToken || response.data?.token`

즉, 현재 프론트의 로그인 API 호출 스펙은 이번 수정 후에야 백엔드와 맞는다.

## 4. 수정된 `TestAccountController.java` 전체 코드

```java
package com.freeline.common.config.init;

import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import com.freeline.domain.auth.entity.EventAdmin;
import com.freeline.domain.auth.repository.EventAdminRepository;

@Slf4j
@RestController
@RequestMapping("/api/test")
@RequiredArgsConstructor
public class TestAccountController {

    private static final String DEFAULT_PASSWORD = "1234";
    private static final String EVENT_ADMIN_EMAIL = "admin@test.com";
    private static final String EVENT_ADMIN_NAME = "총괄테스터";

    private final EventAdminRepository eventAdminRepository;
    private final PasswordEncoder passwordEncoder;

    @GetMapping("/seed-admin")
    public String seedAdmin() {
        final boolean created = createEventAdminIfAbsent();

        return created
                ? "테스트용 EventAdmin 계정을 생성했습니다."
                : "테스트용 EventAdmin 계정이 이미 존재합니다.";
    }

    private boolean createEventAdminIfAbsent() {
        if (eventAdminRepository.existsByEmail(EVENT_ADMIN_EMAIL)) {
            return false;
        }

        final EventAdmin eventAdmin = EventAdmin.builder()
                .email(EVENT_ADMIN_EMAIL)
                .password(passwordEncoder.encode(DEFAULT_PASSWORD))
                .name(EVENT_ADMIN_NAME)
                .verified(true)
                .build();

        eventAdminRepository.save(eventAdmin);
        log.info("[TestAccount] EventAdmin seeded. email={}", EVENT_ADMIN_EMAIL);
        return true;
    }
}
```

## 5. 함께 수정한 파일

이번 작업에서 실제로 변경한 파일은 아래와 같다.

- `src/main/java/com/freeline/common/config/init/TestAccountController.java`
- `src/main/java/com/freeline/common/config/SecurityConfig.java`
- `C:\SSAFY\Project\semester2_01\fe\freeline-super\src\lib\api\auth.ts`
- `C:\SSAFY\Project\semester2_01\fe\freeline-super\src\app\login\page.tsx`

## 6. 실행 및 검증 결과

### 6-1. 백엔드 검증

아래 명령으로 검증했다.

```bash
./gradlew compileJava checkstyleMain
```

결과:

- `BUILD SUCCESSFUL`

즉, 백엔드 변경은 컴파일과 메인 체크스타일을 통과했다.

### 6-2. 프론트 검증

아래 명령으로 프론트 정적 검증을 시도했다.

```bash
npm run lint
```

결과:

- 실패

하지만 실패 원인은 이번 작업으로 새로 만든 문제라기보다, 저장소에 이미 누적되어 있던 기존 ESLint 오류들이다.

확인된 기존 오류 예시:

- `src/app/page.tsx`의 `react-hooks/set-state-in-effect`
- 여러 파일의 `@typescript-eslint/no-explicit-any`
- `src/lib/api/auth.ts` 내부 기존 `any` 타입 사용

반면 이번 로그인 수정과 직접 관련된 핵심 정합성은 아래처럼 맞췄다.

- 로그인 요청 바디를 `{ id, password }` 형태로 변경
- 백엔드 공통 응답 래퍼 기준으로 `accessToken` 파싱 위치 수정
- 로그인 페이지의 `catch` 구문은 `unknown` + `axios.isAxiosError`로 보정

즉, **프론트 로그인 API 호출 구조 자체는 이제 백엔드와 맞지만**, 프론트 프로젝트 전체 lint는 기존 누적 오류 때문에 아직 통과하지 않는다.

## 7. 최종 결론

이번 작업으로 배포 서버에서도 사용할 수 있는 단일 EventAdmin 시딩 API를 제공했다.

- 시딩 엔드포인트:
  - `GET /api/test/seed-admin`
- 생성 계정:
  - `admin@test.com / 1234`

또한 프론트 `freeline-super`의 로그인 호출을 점검한 결과, 기존에는 요청 필드명과 응답 토큰 파싱이 백엔드와 맞지 않았고, 이 부분을 함께 수정했다.

따라서 현재 상태는 다음과 같이 정리할 수 있다.

- 백엔드 시딩 API: 구현 완료
- 배포 환경 접근 허용: 반영 완료
- 프론트 로그인 API 스펙 정합성: 수정 완료
- 실제 배포 서버 대상 실호출 E2E: 이번 작업에서는 미실행
- 프론트 전체 lint: 기존 누적 오류로 실패
