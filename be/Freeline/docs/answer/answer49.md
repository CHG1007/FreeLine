# prompt49 실행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt49.md` 요구사항에 따라 기존 API 호출 방식의 테스트 계정 시딩을 폐기하고, 스프링 부트 서버 구동 시 자동으로 `EventAdmin` 계정을 초기화하는 방식으로 전환했다.

이번 작업에서 수행한 핵심 변경은 아래와 같다.

- 신규 생성
  - `src/main/java/com/freeline/common/config/init/AdminAccountInitializer.java`
- 삭제
  - `src/main/java/com/freeline/common/config/init/TestAccountController.java`
- 정리
  - `SecurityConfig.java`에서 `/api/test/**` 예외 제거
  - `JwtAuthenticationFilter.java`에서 `/api/test/**` 우회 경로 제거
- 프론트 점검
  - `C:\SSAFY\Project\semester2_01\fe\freeline-super` 로그인 요청/응답 구조 재확인

## 2. 백엔드 구현 내용

### 2-1. `AdminAccountInitializer` 구현

요구사항에 맞춰 `@Component` + `ApplicationRunner` 기반 자동 초기화 컴포넌트를 생성했다.

적용 내용:

- 애플리케이션 구동 완료 후 `run(...)` 실행
- `EventAdmin` 단일 계정 자동 생성
- 계정 정보
  - 이메일: `admin@test.com`
  - 비밀번호: `1234`
  - 이름: `총괄테스터`
  - `verified = true`
- 비밀번호는 반드시 `PasswordEncoder`로 암호화 후 저장
- `existsByEmail(...)` 기반 멱등 처리
- 클래스 레벨 `@Transactional` 적용

### 2-2. 멱등성 처리

서버가 여러 번 재시작되어도 중복 계정이 생기지 않도록 아래 로직을 넣었다.

- `eventAdminRepository.existsByEmail("admin@test.com") == true`
  - 이미 있으면 생성하지 않고 종료
- 존재하지 않을 때만 `save(...)`

즉, 운영/개발 환경에서 서버 재배포가 반복되어도 동일 계정이 중복 생성되지 않는다.

### 2-3. 트랜잭션 처리 방식

`AdminAccountInitializer` 클래스에 `@Transactional`을 적용했다.

이렇게 하면 `run(...)` 내부에서 수행하는 아래 동작이 하나의 트랜잭션 경계 안에서 처리된다.

- 존재 여부 조회
- 신규 `EventAdmin` 엔티티 생성
- 저장

### 2-4. 기존 `TestAccountController` 삭제

기존 API 기반 시딩 파일은 요구사항에 맞게 프로젝트에서 삭제했다.

- 삭제 파일
  - `src/main/java/com/freeline/common/config/init/TestAccountController.java`

즉, 이제는 `/api/test/seed-admin` 같은 테스트용 외부 호출 경로가 더 이상 존재하지 않는다.

## 3. 신규 생성한 `AdminAccountInitializer.java` 전체 코드

```java
package com.freeline.common.config.init;

import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import com.freeline.domain.auth.entity.EventAdmin;
import com.freeline.domain.auth.repository.EventAdminRepository;

@Slf4j
@Component
@Transactional
@RequiredArgsConstructor
public class AdminAccountInitializer implements ApplicationRunner {

    private static final String DEFAULT_PASSWORD = "1234";
    private static final String EVENT_ADMIN_EMAIL = "admin@test.com";
    private static final String EVENT_ADMIN_NAME = "총괄테스터";

    private final EventAdminRepository eventAdminRepository;
    private final PasswordEncoder passwordEncoder;

    @Override
    public void run(final ApplicationArguments args) {
        if (eventAdminRepository.existsByEmail(EVENT_ADMIN_EMAIL)) {
            log.info("[AdminAccountInitializer] EventAdmin already exists. email={}", EVENT_ADMIN_EMAIL);
            return;
        }

        final EventAdmin eventAdmin = EventAdmin.builder()
                .email(EVENT_ADMIN_EMAIL)
                .password(passwordEncoder.encode(DEFAULT_PASSWORD))
                .name(EVENT_ADMIN_NAME)
                .verified(true)
                .build();

        eventAdminRepository.save(eventAdmin);
        log.info("[AdminAccountInitializer] EventAdmin initialized. email={}", EVENT_ADMIN_EMAIL);
    }
}
```

## 4. 관련 백엔드 정리 사항

### 4-1. `SecurityConfig` 정리

기존에는 테스트 API를 열어두기 위해 `/api/test/**`가 `permitAll()`에 포함돼 있었다.  
하지만 이제 `TestAccountController`를 삭제했으므로 이 예외는 더 이상 필요하지 않다.

따라서 아래 항목을 제거했다.

- `"/api/test/**"` permitAll 경로

### 4-2. `JwtAuthenticationFilter` 정리

기존에는 테스트 API 경로를 커스텀 JWT 필터의 우회 목록(`EXCLUDED_PATHS`)에도 넣어 두었다.  
마찬가지로 테스트 API 삭제에 맞춰 아래 경로를 제거했다.

- `"/api/test/**"`

즉, API 기반 시딩 흔적은 보안 설정에서도 함께 정리됐다.

## 5. 프론트엔드 로그인 호출 로직 점검 결과

### 5-1. 요청 바디 필드명 점검

백엔드 로그인 요청 DTO는 아래 스펙이다.

- `LoginReqDto`
  - `id`
  - `password`

프론트 `freeline-super` 현재 코드를 다시 확인한 결과, 로그인 요청은 이미 아래처럼 맞춰져 있었다.

```ts
authApi.login({ id: email, password })
```

즉, 예전의 `{ email, password }` 불일치 문제는 현재 코드 기준으로 이미 수정된 상태이며, 이번 작업에서 추가 수정은 필요하지 않았다.

### 5-2. 응답 토큰 파싱 점검

백엔드는 공통 응답 래퍼 `BaseResponse<T>`를 사용하므로 로그인 응답의 실제 토큰 위치는 아래다.

- `response.data.data.accessToken`

프론트 현재 코드도 아래처럼 이를 포함해 파싱하고 있었다.

```ts
const token = response.data?.data?.accessToken || response.data?.accessToken || response.data?.token;
```

즉, 현재 프론트 로그인 로직은 백엔드 공통 응답 구조와 정합성이 맞는다.

### 5-3. 최종 판단

이번 prompt49 작업 기준으로는 프론트 로그인 쪽에 **추가 수정이 필요하지 않았다.**

이미 정합성이 맞는 상태:

- 로그인 요청 필드명: `id`
- 비밀번호 필드명: `password`
- 토큰 파싱 위치: `response.data.data.accessToken`

## 6. 실행 및 검증 결과

아래 명령으로 백엔드 컴파일 및 체크스타일 검증을 수행했다.

```bash
./gradlew compileJava checkstyleMain
```

결과:

- `BUILD SUCCESSFUL`

즉, `AdminAccountInitializer` 신규 추가와 기존 API 삭제, 보안 설정 정리까지 현재 프로젝트 기준으로 정상 컴파일된다.

또한 프론트 스캔 결과, 로그인 관련 핵심 정합성은 이미 맞는 상태임을 재확인했다.

## 7. 최종 요약

이번 작업으로 테스트용 총괄 관리자 계정 생성 방식이 다음처럼 변경되었다.

- 이전 방식
  - `/api/test/seed-admin` 호출로 수동 생성
- 현재 방식
  - 서버 구동 시 `AdminAccountInitializer`가 자동 생성

최종 상태:

- `admin@test.com / 1234` 계정은 서버 부팅 시 자동 초기화
- `TestAccountController.java`는 프로젝트에서 삭제 완료
- 관련 보안 예외(`/api/test/**`)도 함께 정리 완료
- 프론트 `freeline-super` 로그인 로직은 현재 백엔드 스펙과 일치

즉, 인프라 차단이나 수동 호출 번거로움 없이, 서버 기동만으로 프론트엔드 팀이 총괄 관리자 로그인 테스트를 진행할 수 있는 구조로 전환되었다.
