# prompt56 결과 보고서

## 1. 결론

원인은 DB가 아니라 **애플리케이션 시작 시 자동 실행되는 Java 초기화 로직**입니다.

`admin@test.com / 1234` 계정은 `ddl.sql`에서 만들어지는 것이 아니라, 서버가 올라올 때 `ApplicationRunner`가 직접 `event_admins` 테이블에 저장합니다. 따라서 DB를 순수 DDL만으로 초기화해도, **애플리케이션이 한 번 기동되면 해당 계정이 다시 생성**됩니다.

즉 이번 현상은 다음 순서로 설명됩니다.

1. `ddl.sql`로 빈 테이블만 생성한다.
2. Spring Boot 애플리케이션이 기동된다.
3. `AdminAccountInitializer`가 실행된다.
4. `event_admins`에 `admin@test.com`이 없으면 `1234` 비밀번호로 새 계정을 저장한다.
5. 이후 `AuthService.login()`은 그 계정을 **정상적인 DB 사용자**로 조회하여 로그인시킨다.

정리하면, **인증 우회 백도어가 있는 것이 아니라 시작 시 더미 관리자 계정을 자동 삽입하는 초기화 코드가 남아 있는 상태**입니다.

---

## 2. 집중 스캔 결과

### 2-1. SQL 데이터 스크립트 확인 결과

확인 대상:

- `src/main/resources/data.sql`
- `src/main/resources/import.sql`
- `src/main/resources/dummy.sql`
- `src/main/resources/application.yml`

확인 결과:

- `data.sql`, `import.sql` 파일은 존재하지 않았습니다.
- `application.yml`에는 `schema-locations: classpath:ddl.sql`만 설정되어 있습니다.
- 즉 Spring Boot 자동 SQL 초기화는 **DDL 스키마 적용만 수행**합니다.
- `dummy.sql`은 존재하지만, 자동 실행 대상으로 연결되어 있지 않습니다.
- 게다가 `dummy.sql`에 들어 있는 계정은 `admin@test.com`이 아니라 `admin@freeline.com`입니다.

관련 근거:

```yaml
# src/main/resources/application.yml
spring:
  sql:
    init:
      mode: always
      schema-locations: classpath:ddl.sql
      continue-on-error: false
```

```sql
-- src/main/resources/dummy.sql
INSERT INTO event_admins (email, password, name, verified)
VALUES ('admin@freeline.com', ... , '관리자', TRUE)
```

판단:

- 이번 현상의 직접 원인은 SQL seed 파일이 아닙니다.
- `dummy.sql`도 `admin@test.com`과 무관합니다.

---

### 2-2. Java 초기화 로직 확인 결과

이번 이슈의 직접 원인은 아래 파일입니다.

- 파일: `src/main/java/com/freeline/common/config/init/AdminAccountInitializer.java`
- 클래스: `AdminAccountInitializer`
- 실행 방식: `ApplicationRunner`
- 핵심 메서드:
  - `run(ApplicationArguments args)`
  - `initializeAdminAccount()`

이 클래스는 `@Component`로 등록되어 있어서 **애플리케이션 시작 시 자동 실행**됩니다.

문제 코드 발췌:

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class AdminAccountInitializer implements ApplicationRunner {

    private static final String DEFAULT_PASSWORD = "1234";
    private static final String EVENT_ADMIN_EMAIL = "admin@test.com";
    private static final String EVENT_ADMIN_NAME = "총괄테스터";
    private static final String EVENT_ADMIN_ORGANIZATION = "Freeline";
```

위 상수 정의만 봐도, 지금 로그인되는 임시 관리자 계정의 출처가 명확합니다.

실제 실행 흐름:

```java
@Override
public void run(final ApplicationArguments args) {
    log.info("[AdminAccountInitializer] Startup seed check started. email={}", EVENT_ADMIN_EMAIL);

    try {
        transactionTemplate.executeWithoutResult(status -> initializeAdminAccount());
    } catch (Exception e) {
        ...
        throw e;
    }
}
```

위 코드는 서버 시작 시 `initializeAdminAccount()`를 반드시 태웁니다.

실제 계정 생성 로직:

```java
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

    final EventAdmin saved = eventAdminRepository.saveAndFlush(eventAdmin);

    if (saved.getId() == null || !eventAdminRepository.existsByEmail(EVENT_ADMIN_EMAIL)) {
        throw new IllegalStateException("Default EventAdmin was not persisted successfully.");
    }
}
```

핵심 포인트:

- `eventAdminRepository.existsByEmail("admin@test.com")`로 존재 여부를 확인
- 없으면 `passwordEncoder.encode("1234")`로 비밀번호를 암호화
- `saveAndFlush()`로 즉시 DB에 저장

즉, **빈 DB라도 서버가 뜨는 순간 자동으로 관리자 계정이 다시 생깁니다.**

---

### 2-3. 인증(Auth/Security) 하드코딩 여부 확인 결과

확인 대상:

- `src/main/java/com/freeline/domain/auth/service/AuthService.java`
- `SecurityConfig` 계열 설정
- 전역 검색: `admin@test.com`, `1234`

확인 결과:

- `AuthService.login()`에는 `admin@test.com` 특례 통과 로직이 없습니다.
- DB에서 `findByEmail()`로 사용자를 조회한 뒤, 저장된 비밀번호 해시와 비교하는 **정상 인증 흐름**입니다.
- `SecurityConfig`에서도 특정 이메일을 무조건 통과시키는 설정은 확인되지 않았습니다.

관련 코드:

```java
@Transactional
public LoginResDto login(final LoginReqDto req) {
    String identifier = req.id();

    if (identifier.contains("@")) {
        var eventAdminOpt = eventAdminRepository.findByEmail(identifier);
        if (eventAdminOpt.isPresent()) {
            EventAdmin eventAdmin = eventAdminOpt.get();
            validatePassword(req.password(), eventAdmin.getPassword());
            return generateLoginResponse(eventAdmin.getId(), Role.EVENT_ADMIN, eventAdmin.getEmail());
        }
    }

    ...

    throw new AuthException(ErrorCode.USER_NOT_FOUND);
}
```

판단:

- 로그인 성공의 이유는 “하드코딩 백도어”가 아니라
- **초기화 코드가 먼저 DB에 계정을 심어놓기 때문**입니다.

---

## 3. 원인 파일 및 위치 정리

### 직접 원인

- 파일 경로: `src/main/java/com/freeline/common/config/init/AdminAccountInitializer.java`
- 클래스명: `AdminAccountInitializer`
- 메서드명:
  - `run(ApplicationArguments args)`
  - `initializeAdminAccount()`

### 보조 확인 근거

- 파일 경로: `src/main/java/com/freeline/domain/auth/service/AuthService.java`
- 메서드명: `login(LoginReqDto req)`
- 의미: DB 조회 기반 정상 로그인임을 확인

- 파일 경로: `src/main/resources/application.yml`
- 설정 위치: `spring.sql.init.schema-locations: classpath:ddl.sql`
- 의미: SQL 자동 실행 범위가 `ddl.sql`뿐임을 확인

- 파일 경로: `src/main/resources/dummy.sql`
- 의미: 자동 실행 대상도 아니고, 이메일도 `admin@freeline.com`이라 이번 현상과 불일치

---

## 4. 왜 “DB가 비어 있는데도 로그인”처럼 보였는가

운영자가 보기에는 “DDL만 반영했으니 데이터가 비어 있다”고 생각하기 쉽지만, 실제 런타임에서는 아래 일이 추가로 일어납니다.

1. 서버가 기동됨
2. Spring이 `@Component` 스캔으로 `AdminAccountInitializer` 빈을 등록함
3. `ApplicationRunner`가 실행됨
4. `admin@test.com` 계정이 없으면 새로 생성함
5. Swagger / 프론트 로그인 시 `AuthService`가 그 계정을 조회함
6. 비밀번호 `1234`가 일치하면 정상 로그인됨

즉 “DB가 비어 있는 상태”는 **애플리케이션 완전 기동 직전까지의 상태**이고, 기동 완료 후에는 더 이상 빈 DB가 아닙니다.

---

## 5. 운영 배포 가이드

정식 운영 서버 오픈 전에 이 로직은 그대로 두면 안 됩니다. 이유는 단순합니다. 누구나 알 수 있는 고정 계정/고정 비밀번호가 서버 기동 시 자동 생성되는 구조이기 때문입니다.

권고 순서는 아래와 같습니다.

### 5-1. 최우선 권고: 운영 환경에서 완전히 비활성화

가장 안전한 방법은 `AdminAccountInitializer`를 운영 환경에서 실행되지 않도록 막는 것입니다.

권장 방식 예시:

- `@Profile("local")`, `@Profile("dev")` 등으로 로컬/개발 환경에만 제한
- 또는 `@ConditionalOnProperty`로 명시적인 플래그가 켜졌을 때만 동작하게 변경
- 또는 클래스 자체 삭제

운영 환경에서는 “서버 시작 시 자동 더미 계정 생성” 자체가 없어야 합니다.

### 5-2. 계정 부트스트랩은 수동 절차로 분리

운영에 초기 관리자 계정이 꼭 필요하다면, 애플리케이션 코드에 하드코딩해서 자동 생성할 것이 아니라 아래 중 하나로 분리하는 것이 맞습니다.

- 1회성 운영용 SQL 또는 마이그레이션 스크립트
- 관리자 계정 생성 전용 운영 명령
- 별도의 배포 초기화 절차 문서화

즉 “앱이 뜰 때마다 알아서 넣는 방식”이 아니라, **운영자가 의도적으로 수행하는 절차**로 바꿔야 합니다.

### 5-3. 이미 운영 DB에 생성되었는지도 점검 필요

이 로직이 한 번이라도 운영에서 실행되었다면, DB에 `admin@test.com` 계정이 이미 남아 있을 수 있습니다.

배포 전 최소 확인 항목:

```sql
SELECT id, email, name, verified
FROM event_admins
WHERE email = 'admin@test.com';
```

결과가 존재하면, 운영 정책에 따라 즉시 삭제 또는 비활성화 여부를 판단해야 합니다.

### 5-4. 기술 부채(Tech Debt) 관점 평가

현재 구조는 단기 개발 편의성은 높지만, 운영 안정성과 보안 측면에서 기술 부채가 큽니다.

문제점:

- 계정 정보가 코드에 하드코딩되어 있음
- 실행 조건이 프로파일로 분리되지 않음
- 서버 기동만으로 운영 데이터가 변조됨
- “DB는 비어 있다”는 운영 가정과 실제 런타임 동작이 불일치함

이 부채를 방치하면 다음 문제가 반복될 수 있습니다.

- 운영에서 의도치 않은 테스트 계정 재생성
- 보안 감사 시 치명적 지적
- 환경별 동작 차이로 인한 장애 분석 혼선

---

## 6. 최종 판단

`admin@test.com` 로그인이 가능한 정확한 출처는 `ddl.sql`도 아니고, `AuthService`의 하드코딩 우회도 아닙니다.

정확한 원인은 아래 한 줄로 요약됩니다.

> `AdminAccountInitializer`가 애플리케이션 시작 시 `admin@test.com / 1234` 계정을 자동 생성하고, `AuthService`는 그 계정을 정상 사용자로 조회해 로그인시키고 있다.

따라서 정식 운영 오픈 전에는 이 초기화 로직을 반드시 제거하거나, 최소한 `local/dev` 프로파일로 격리해야 합니다.
