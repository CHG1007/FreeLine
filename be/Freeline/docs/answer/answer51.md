# prompt51 실행 결과 보고서

## 1. 결론 요약

이번 이슈를 실제 저장소 기준으로 다시 점검한 결과, prompt의 가정과 달리 **현재 브랜치에는 `AdminAccountInitializer.java` 파일 자체가 존재하지 않았다.**

즉, 이번 로그인 실패의 가장 직접적인 원인은 아래 둘 중 전자에 가깝다.

1. `admin@test.com` 계정을 넣는 초기화 로직이 저장 실패했다.
2. **초기화 로직 자체가 현재 코드베이스에서 사라져 더 이상 실행되지 않는다.**

현재 상태는 2번이다.  
따라서 `USER_NOT_FOUND`는 “저장 후 롤백”보다 **시드 로직 미실행**으로 설명하는 것이 더 정확하다.

이와 함께 요청한 3가지 관점도 추가 검증했다.

- `EventAdmin` 엔티티의 필수 제약조건 누락 여부
- `AdminAccountInitializer` 예외 로깅/트랜잭션 보강
- `ddl-auto` 또는 DB 초기화 설정이 데이터를 지우는지 여부

최종적으로:

- `AdminAccountInitializer`를 새로 복원했다.
- `saveAndFlush()` + `TransactionTemplate` + `log.error(..., e)` 기반으로 실패 원인을 명확히 남기도록 보강했다.
- 컴파일 검증까지 완료했다.

---

## 2. 원인 분석

### 2-1. 가장 직접적인 원인: `AdminAccountInitializer` 파일 부재

점검 대상 경로:

- `src/main/java/com/freeline/common/config/init/AdminAccountInitializer.java`

확인 결과:

- 현재 워크트리에는 해당 파일이 없었다.
- 저장소 전체 검색에서도 `AdminAccountInitializer`, `admin@test.com`, `ApplicationRunner` 기반 시딩 로직이 더 이상 검색되지 않았다.

즉, 서버 시작 시 `admin@test.com` 계정을 넣어줄 컴포넌트가 아예 빈으로 등록되지 않는 상태였다.

이 사실 하나만으로도 아래 로그인 실패는 자연스럽게 설명된다.

- `AuthService.login()` 은 이메일 로그인 시 `eventAdminRepository.findByEmail(identifier)` 만 조회
- DB에 계정이 없으면 즉시 `USER_NOT_FOUND` 예외 발생

따라서 현재 증상의 1차 원인은 **초기화 저장 실패**라기보다 **초기화 로직 삭제/부재**다.

---

### 2-2. 엔티티 제약조건 검증 결과

점검 파일:

- `src/main/java/com/freeline/domain/auth/entity/EventAdmin.java`
- `src/main/java/com/freeline/common/entity/BaseEntity.java`

`EventAdmin` 엔티티의 실제 필수 필드는 아래뿐이다.

- `email` : `@Column(nullable = false, unique = true)`
- `password` : `@Column(nullable = false)`

선택 필드:

- `name`
- `organization`
- `verified` 는 primitive boolean + 기본값 존재

`BaseEntity` 쪽도 아래처럼 `nullable = false`가 명시돼 있지는 않다.

- `createdAt`
- `updatedAt`

그리고 `@EnableJpaAuditing` 이 `FreelineApplication.java` 에 이미 활성화되어 있다.

따라서 prompt에서 우려한 “필수 필드 누락으로 `save()` 시 조용히 실패했을 가능성”은 **현재 `EventAdmin` 구조 기준으로는 낮다.**

정리하면:

- `email`, `password` 만 채우면 기본 저장은 가능하다.
- `name`, `organization` 누락은 저장 실패 원인이 아니다.
- `phoneNumber`, `company` 같은 숨겨진 필수 컬럼도 현재 엔티티/상속 구조에는 없다.

즉, **엔티티 제약조건 자체가 현재 장애의 핵심 원인은 아니다.**

---

### 2-3. DB 초기화 / ddl-auto 충돌 여부

점검 파일:

- `src/main/resources/application.yml`
- `src/main/resources/application-live.yml`
- `src/main/resources/ddl.sql`

확인 결과:

- `spring.jpa.hibernate.ddl-auto: ${JPA_DDL_AUTO:none}`
- 기본값은 `none`
- `application-live.yml` 에는 별도 `ddl-auto` override 없음
- `ddl.sql` 은 `CREATE TABLE IF NOT EXISTS ...` 위주이며 `DROP TABLE` 문이 없다
- `spring.sql.init.mode=always` 이지만, 현재 스키마 SQL은 “생성”만 수행하고 기존 데이터를 지우지 않는다

즉, 커밋된 설정만 보면:

- `create`
- `create-drop`
- `drop-and-create`

같은 위험한 설정은 없다.

추가로 저장소 전체 검색 기준:

- `JPA_DDL_AUTO=create`
- `JPA_DDL_AUTO=create-drop`

를 주입하는 코드/설정도 현재 repo 안에서는 찾지 못했다.

따라서 **현재 저장소 기준으로는 ddl-auto 때문에 저장 직후 계정이 날아가는 구조는 아니다.**

단, 외부 배포 환경(예: 비밀변수/서버 환경변수)에서 `JPA_DDL_AUTO=create-drop` 같은 값을 강제로 주입하면 상황이 달라질 수 있다.  
하지만 그것은 이번 코드 스캔 범위 밖의 외부 운영 설정 문제다.

---

## 3. 코드 보강 내용

이번 작업에서는 실제 누락된 `AdminAccountInitializer`를 다시 생성하면서, prompt가 요구한 예외 로깅/트랜잭션/데이터 무결성 보강을 함께 반영했다.

적용한 보강 포인트:

1. `ApplicationRunner` 기반으로 서버 구동 시 자동 실행
2. `TransactionTemplate` 으로 초기화 로직 전체를 명시적 트랜잭션 안에서 수행
3. `save()` 대신 `saveAndFlush()` 사용
4. 실패 시 `log.error(..., e)` 로 스택 트레이스 전체 출력
5. 저장 후 `id` 와 `existsByEmail(...)` 를 다시 확인해 실제 반영 여부 검증
6. 멱등성 보장: 이미 계정이 있으면 재생성하지 않음

---

## 4. 새로 작성한 `AdminAccountInitializer.java` 전체 코드

```java
package com.freeline.common.config.init;

import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Component;
import org.springframework.transaction.support.TransactionTemplate;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import com.freeline.domain.auth.entity.EventAdmin;
import com.freeline.domain.auth.repository.EventAdminRepository;

@Slf4j
@Component
@RequiredArgsConstructor
public class AdminAccountInitializer implements ApplicationRunner {

    private static final String DEFAULT_PASSWORD = "1234";
    private static final String EVENT_ADMIN_EMAIL = "admin@test.com";
    private static final String EVENT_ADMIN_NAME = "총괄테스터";
    private static final String EVENT_ADMIN_ORGANIZATION = "Freeline";

    private final EventAdminRepository eventAdminRepository;
    private final PasswordEncoder passwordEncoder;
    private final TransactionTemplate transactionTemplate;

    @Override
    public void run(final ApplicationArguments args) {
        log.info("[AdminAccountInitializer] Startup seed check started. email={}", EVENT_ADMIN_EMAIL);

        try {
            transactionTemplate.executeWithoutResult(status -> initializeAdminAccount());
        } catch (Exception e) {
            log.error(
                    "[AdminAccountInitializer] Failed to initialize admin account. email={}, message={}",
                    EVENT_ADMIN_EMAIL,
                    e.getMessage(),
                    e
            );
            throw e;
        }
    }

    private void initializeAdminAccount() {
        if (eventAdminRepository.existsByEmail(EVENT_ADMIN_EMAIL)) {
            log.info("[AdminAccountInitializer] EventAdmin already exists. email={}", EVENT_ADMIN_EMAIL);
            return;
        }

        final EventAdmin eventAdmin = EventAdmin.builder()
                .email(EVENT_ADMIN_EMAIL)
                .password(passwordEncoder.encode(DEFAULT_PASSWORD))
                .name(EVENT_ADMIN_NAME)
                .organization(EVENT_ADMIN_ORGANIZATION)
                .verified(true)
                .build();

        log.info(
                "[AdminAccountInitializer] Creating default EventAdmin. email={}, name={}, organization={}",
                EVENT_ADMIN_EMAIL,
                EVENT_ADMIN_NAME,
                EVENT_ADMIN_ORGANIZATION
        );

        final EventAdmin saved = eventAdminRepository.saveAndFlush(eventAdmin);

        if (saved.getId() == null || !eventAdminRepository.existsByEmail(EVENT_ADMIN_EMAIL)) {
            throw new IllegalStateException("Default EventAdmin was not persisted successfully.");
        }

        log.info(
                "[AdminAccountInitializer] EventAdmin initialized successfully. id={}, email={}",
                saved.getId(),
                saved.getEmail()
        );
    }
}
```

---

## 5. 보강 코드가 해결하는 문제

### 5-1. “파일이 없어 실행조차 안 되는 문제” 해결

현재 브랜치에서 가장 큰 문제였던 `AdminAccountInitializer` 부재를 해소했다.

이제 서버 시작 시 해당 빈이 실제로 등록되고 실행된다.

### 5-2. “저장 실패했는데 원인이 로그에 안 남는 문제” 해결

기존 prompt49 기준 코드는 단순 `save(...)` + `log.info(...)` 정도였기 때문에, 저장 시점 예외가 발생하면 원인이 startup 로그 안에 섞여 찾기 어려웠다.

이번 보강에서는:

- `try-catch`
- `log.error(..., e)`
- `saveAndFlush()`

를 적용해서 DB 제약조건 위반, flush 시점 예외, 트랜잭션 롤백 원인이 모두 명확히 로그에 남는다.

### 5-3. “실제로 DB에 들어갔는지 불명확한 문제” 해결

이번 보강에서는 저장 후 아래 두 가지를 동시에 확인한다.

- `saved.getId() != null`
- `existsByEmail(EVENT_ADMIN_EMAIL) == true`

즉, 단순히 `save()` 호출만 하고 끝내지 않고 **실제 영속화 결과까지 확인**한다.

---

## 6. 수정 후 판단

이번 스캔 결과를 종합하면 다음과 같다.

### 사실 1. `EventAdmin` 엔티티 제약조건 문제는 아니다

- 필수 필드는 `email`, `password` 뿐이다.
- 현재 초기화 코드에서는 둘 다 채운다.
- 따라서 엔티티 누락 필드로 저장 실패할 가능성은 낮다.

### 사실 2. 기본 JPA/SQL 설정이 계정을 날리는 구조는 아니다

- 기본 `ddl-auto` 는 `none`
- `ddl.sql` 은 `CREATE TABLE IF NOT EXISTS` 만 수행
- 저장소 기준 `create-drop` 사용 흔적 없음

### 사실 3. 현재 장애의 가장 직접적인 원인은 초기화 클래스 부재다

- `AdminAccountInitializer` 파일이 현재 코드베이스에서 사라져 있었다.
- 따라서 `admin@test.com` 계정이 생성되지 않았고
- 로그인 시 `USER_NOT_FOUND` 로 이어졌다.

즉, **이번 이슈의 핵심 원인은 “저장 후 롤백”보다 “초기화 컴포넌트 자체가 없어서 시딩이 아예 실행되지 않은 상태”라고 보는 것이 가장 정확하다.**

---

## 7. 실행 검증 결과

아래 명령으로 컴파일 검증을 수행했다.

```bash
./gradlew compileJava
```

결과:

- `BUILD SUCCESSFUL`

즉, 새로 복원한 `AdminAccountInitializer` 는 현재 프로젝트 기준으로 정상 컴파일된다.

---

## 8. 최종 정리

이번 prompt51 작업에서 확인된 핵심은 다음과 같다.

1. 현재 브랜치에는 `AdminAccountInitializer.java` 가 없었고, 이것이 가장 직접적인 장애 원인이다.
2. `EventAdmin` 엔티티에는 `email`, `password` 외의 숨은 필수 제약조건이 없다.
3. 기본 `ddl-auto` 는 `none` 이며, 커밋된 설정만 보면 저장 직후 DB가 초기화되는 구조는 아니다.
4. 초기화 클래스를 새로 복원하면서 트랜잭션/flush/예외 로그를 강화했다.

따라서 이제 서버 구동 시:

- `admin@test.com`
- `1234`

계정이 자동으로 생성되어야 하며,  
만약 DB 저장이 다시 실패하더라도 이번에는 startup 로그에 실패 원인이 명확히 남는다.
