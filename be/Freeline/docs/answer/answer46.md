# prompt46 실행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt46.md` 요구사항에 따라 로컬 테스트용 계정을 한 번의 API 호출로 생성하는 `TestAccountController`를 신규 구현했다.

- 생성 파일
    - `src/main/java/com/freeline/common/config/init/TestAccountController.java`
- 제공 API
    - `GET /api/test/seed-accounts`
- 반환 형식
    - `String`

이번 구현은 다음 요구사항을 충족하도록 작성했다.

- `EventAdmin` 테스트 계정 생성
    - 이메일: `admin@test.com`
    - 비밀번호: `1234`
    - 이름: `총괄테스터`
    - `verified = true`
- `BoothAdmin` 테스트 계정 생성
    - 로그인 ID: `booth_admin`
    - 비밀번호: `1234`
    - 이름: `부스테스터`
    - `boothId = 1L`
- 비밀번호는 `PasswordEncoder`로 암호화 후 저장
- 여러 번 호출해도 중복 저장되지 않도록 멱등성 보장

추가로, 이 API는 테스트/로컬 목적이 명확하므로 `@Profile("local")`을 붙여 로컬 프로필에서만 활성화되도록 제한했다.

## 2. 구현 상세

### 2-1. 주입한 의존성

- `EventAdminRepository`
    - `existsByEmail("admin@test.com")` 체크용
- `BoothAdminRepository`
    - `findByLoginId("booth_admin")` 체크용
- `BoothRepository`
    - `booth_id = 1L` FK 대상 존재 여부 확인용
- `PasswordEncoder`
    - 평문 `1234` 암호화용

### 2-2. 멱등성 처리 방식

- 이벤트 관리자:
    - `eventAdminRepository.existsByEmail(EVENT_ADMIN_EMAIL)`가 `true`면 생성하지 않음
- 부스 관리자:
    - `boothAdminRepository.findByLoginId(BOOTH_ADMIN_LOGIN_ID).isPresent()`면 생성하지 않음

즉, 같은 API를 여러 번 호출해도 동일 계정이 중복 저장되지 않는다.

### 2-3. 비밀번호 저장 방식

두 계정 모두 아래와 같이 저장 전에 `passwordEncoder.encode("1234")`를 적용했다.

- EventAdmin 비밀번호
- BoothAdmin 비밀번호

이렇게 해야 프론트엔드에서 실제 로그인 API를 호출할 때 Security 인증 로직과 일관되게 동작한다.

### 2-4. BoothAdmin의 이메일 처리

`BoothAdmin` 엔티티는 `email` 컬럼이 `nullable = false`라서, prompt에 직접 적혀 있지는 않았지만 실제 저장을 위해 이메일 값을 추가로 지정해야 했다.

그래서 아래 값으로 보완했다.

- `booth_admin@test.com`

### 2-5. boothId = 1L FK 안전장치

`booth_admins.booth_id`는 `booths.id`를 참조하는 FK다.
따라서 부스 `1L`이 실제로 없으면 저장 시 실패할 수 있다.

이번 구현에서는 단순히 save를 시도하는 대신, 먼저 아래 검사를 넣었다.

- `boothRepository.existsById(1L)`

없으면 명확한 메시지의 `IllegalStateException`을 던지도록 했다.

이렇게 해두면 프론트엔드 팀원이 Swagger나 브라우저에서 API를 쳤을 때, 단순 DB 에러 대신 왜 실패했는지 바로 알 수 있다.

## 3. 생성한 TestAccountController 전체 코드

```java
package com.freeline.common.config.init;

import org.springframework.context.annotation.Profile;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import com.freeline.domain.auth.entity.BoothAdmin;
import com.freeline.domain.auth.entity.EventAdmin;
import com.freeline.domain.auth.repository.BoothAdminRepository;
import com.freeline.domain.auth.repository.EventAdminRepository;
import com.freeline.domain.booth.repository.BoothRepository;

@Slf4j
@Profile("local")
@RestController
@RequestMapping("/api/test")
@RequiredArgsConstructor
public class TestAccountController {

    private static final String DEFAULT_PASSWORD = "1234";

    private static final String EVENT_ADMIN_EMAIL = "admin@test.com";
    private static final String EVENT_ADMIN_NAME = "총괄테스터";

    private static final String BOOTH_ADMIN_LOGIN_ID = "booth_admin";
    private static final String BOOTH_ADMIN_NAME = "부스테스터";
    private static final String BOOTH_ADMIN_EMAIL = "booth_admin@test.com";
    private static final Long BOOTH_ID = 1L;

    private final EventAdminRepository eventAdminRepository;
    private final BoothAdminRepository boothAdminRepository;
    private final BoothRepository boothRepository;
    private final PasswordEncoder passwordEncoder;

    @GetMapping("/seed-accounts")
    public String seedAccounts() {
        final boolean eventAdminCreated = createEventAdminIfAbsent();
        final boolean boothAdminCreated = createBoothAdminIfAbsent();

        return """
                테스트 계정 시딩 완료
                - EventAdmin(%s): %s
                - BoothAdmin(%s): %s
                """.formatted(
                EVENT_ADMIN_EMAIL,
                eventAdminCreated ? "생성" : "이미 존재",
                BOOTH_ADMIN_LOGIN_ID,
                boothAdminCreated ? "생성" : "이미 존재"
        );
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

    private boolean createBoothAdminIfAbsent() {
        if (boothAdminRepository.findByLoginId(BOOTH_ADMIN_LOGIN_ID).isPresent()) {
            return false;
        }

        if (!boothRepository.existsById(BOOTH_ID)) {
            throw new IllegalStateException("테스트용 BoothAdmin 생성을 위한 booth_id=1 이 존재하지 않습니다.");
        }

        final BoothAdmin boothAdmin = BoothAdmin.builder()
                .boothId(BOOTH_ID)
                .loginId(BOOTH_ADMIN_LOGIN_ID)
                .password(passwordEncoder.encode(DEFAULT_PASSWORD))
                .name(BOOTH_ADMIN_NAME)
                .email(BOOTH_ADMIN_EMAIL)
                .accountIssued(true)
                .active(true)
                .build();

        boothAdminRepository.save(boothAdmin);
        log.info("[TestAccount] BoothAdmin seeded. loginId={}, boothId={}", BOOTH_ADMIN_LOGIN_ID, BOOTH_ID);
        return true;
    }
}
```

## 4. 실행 및 검증 결과

구현 후 아래 명령으로 컴파일 검증을 수행했다.

```bash
./gradlew compileJava
```

결과:

- `BUILD SUCCESSFUL`

즉, 새로 추가한 `TestAccountController`는 현재 프로젝트 기준으로 정상 컴파일된다.

## 5. 최종 정리

이번 작업으로 프론트엔드 팀원이 서버를 띄운 뒤 아래 API를 한 번 호출해서 로컬 로그인 테스트용 계정을 생성할 수 있는 구조가 마련되었다.

- `GET /api/test/seed-accounts`

호출 결과 기대 효과:

- `admin@test.com / 1234` 로 총괄 관리자 로그인 테스트 가능
- `booth_admin / 1234` 로 부스 관리자 로그인 테스트 가능

단, 부스 관리자 계정은 `booth_id = 1L`이 실제 DB에 존재해야 생성된다.
만약 로컬 DB에 부스 1번이 없다면, EventAdmin은 생성되더라도 BoothAdmin 생성은 예외로 중단될 수 있으므로 이 점은 로컬 데이터 준비 상태와 함께 확인해야 한다.
