# Freeline 백엔드 아키텍처/초기 뼈대 진단 보고서

## 사전 확인 및 실행 결과

- 분석 기준 문서: `be/Freeline/Freeline.md`
- 점검 대상: `eventadmin` 도메인 구현, 공통 응답/예외 처리, 설정 파일, DB 스키마, 테스트 구성
- 실행 시도:
  - `be/Freeline` 디렉터리에서 `.\gradlew.bat test` 실행
  - 결과: 실패
  - 실패 원인: `JAVA_HOME is not set and no 'java' command could be found in your PATH.`
- 따라서 이번 보고서는 "실행 가능한 범위의 명령 검증 + 정적 코드 리뷰"를 결합한 결과이며, 애플리케이션 동작 자체는 로컬 Java 환경 설정 후 재검증이 필요하다.

---

## 1. Architecture Overview

현재 프로젝트는 `Freeline.md`에서 요구하는 전형적인 Spring Boot 계층형 구조를 기본적으로 잘 반영하고 있다. 특히 현재 구현된 도메인은 `eventadmin` 하나이며, 이 도메인 안에서 `controller -> service -> repository -> entity` 흐름이 명확하게 구성되어 있다.

### 현재 구조 요약

- `EventAdminController`가 HTTP 요청을 받고 `EventAdminService`만 호출함
  - 근거: `be/Freeline/src/main/java/com/freeline/domain/eventadmin/controller/EventAdminController.java:20-35`
- `EventAdminService`가 중복 이메일 검사, 비밀번호 암호화, 저장, 응답 DTO 변환을 담당함
  - 근거: `be/Freeline/src/main/java/com/freeline/domain/eventadmin/service/EventAdminService.java:18-39`
- DTO ↔ Entity 변환은 `EventAdminConverter`로 분리되어 있음
  - 근거: `be/Freeline/src/main/java/com/freeline/domain/eventadmin/converter/EventAdminConverter.java:9-27`
- 엔티티는 `BaseEntity`를 상속하고, 수정 메서드도 별도로 제공함
  - 근거: `be/Freeline/src/main/java/com/freeline/domain/eventadmin/entity/EventAdmin.java:17-45`
- 공통 응답은 `ResponseUtils`, 공통 예외는 `BusinessException` 및 `GlobalExceptionHandler` 중심으로 설계됨
  - 근거: `be/Freeline/src/main/java/com/freeline/common/util/ResponseUtils.java`
  - 근거: `be/Freeline/src/main/java/com/freeline/common/error/exception/handler/GlobalExceptionHandler.java`

### 리뷰 기준별 판단

| 항목 | 판단 | 근거 |
|---|---|---|
| 1. 레이어 구조 | 대체로 충족 | `EventAdminController`가 Service만 의존하고, Service가 Repository/Converter를 사용 |
| 2. Converter 패턴 | 충족 | `EventAdminConverter`가 DTO ↔ Entity 변환 담당 |
| 3. 불변 객체 사용 | 대체로 충족 | DTO는 `record`, 주요 메서드 파라미터에 `final` 사용 |
| 4. 2단계 Validation | 부분 충족 | Controller의 `@Valid`와 Service의 이메일 중복 검사 존재 |
| 5. 공통 응답/예외 처리 | 부분 충족 | `ResponseUtils`, `BusinessException` 구조는 있음. 다만 DTO Validation 예외 처리 누락 |
| 6. 대기열/노쇼 자동 만료 확장성 | 미구현 | Redis 의존성과 스케줄링 활성화만 존재, 실제 정책 구현 없음 |
| 7. 전체 프로젝트 구조/sql 포함 | 부분 충족 | `schema.sql`은 존재하나 실제 초기화 경로와 코드-스키마 정합성에 리스크 존재 |

종합하면, 현재 상태는 "초기 스켈레톤 + 관리자 가입 도메인 1개 구현" 수준으로 보는 것이 정확하다. 구조 방향은 맞지만, 본격적인 비즈니스 로직 개발 전 반드시 정리해야 할 기반 이슈가 몇 가지 남아 있다.

---

## 2. Strengths

### 2-1. 아키텍처 방향이 문서와 크게 어긋나지 않음

`Freeline.md`가 요구하는 가장 중요한 원칙인 계층 분리와 도메인 패키지 구조는 현재 `eventadmin` 구현에서 잘 지켜지고 있다. Controller가 Service만 호출하고, Service가 트랜잭션과 비즈니스 검증을 담당하며, 변환 책임은 Converter로 분리되어 있어 이후 도메인 확장 시 동일 패턴을 복제하기 좋다.

### 2-2. DTO/Converter/Entity 규칙이 비교적 안정적으로 적용됨

- 요청/응답 DTO가 모두 `record`로 작성되어 불변 객체 원칙을 충족한다.
  - 근거: `be/Freeline/src/main/java/com/freeline/domain/eventadmin/dto/request/EventAdminCreateReqDto.java:9-25`
  - 근거: `be/Freeline/src/main/java/com/freeline/domain/eventadmin/dto/response/EventAdminResDto.java`
- Converter가 별도 클래스로 분리되어 있어 문서에서 금지한 "엔티티 내부 정적 팩토리 남발" 방식으로 흐르지 않았다.
- 엔티티는 `BaseEntity`를 상속하고, 수정 메서드에도 `final` 파라미터가 적용되어 있다.
  - 근거: `be/Freeline/src/main/java/com/freeline/domain/eventadmin/entity/EventAdmin.java:23-45`

### 2-3. 서비스 계층의 역할 분리가 명확함

`EventAdminService`는 다음 작업을 일관된 순서로 처리한다.

1. 중복 이메일 검사
2. 비밀번호 암호화
3. Entity 생성
4. Repository 저장
5. 응답 DTO 변환
6. 운영 로그 기록

이 흐름은 향후 다른 도메인에도 그대로 확장 가능한 좋은 기본형이다.

### 2-4. 예외/응답 표준화 시도가 이미 들어가 있음

- `ResponseUtils.ok()`, `created()`, `noContent()`가 제공되어 응답 형식 통일 기반이 있다.
- `BusinessException`과 도메인 전용 예외(`EventAdminException`)가 분리되어 있어 공통 에러 처리 정책을 확장하기 쉽다.
- `GlobalExceptionHandler`도 이미 여러 예외 타입을 포괄하고 있어, 빠진 케이스만 보강하면 표준화 수준을 끌어올릴 수 있다.

### 2-5. 향후 대기열 기능을 위한 기반 기술 선택은 맞음

- Redis 의존성이 존재함
- `@EnableScheduling`이 활성화되어 있음
  - 근거: `be/Freeline/src/main/java/com/freeline/FreelineApplication.java:9-10`
- `schema.sql`에 `booth_waiting`, `event_policies`, `booth_policies` 등 핵심 테이블이 정의되어 있음

즉, "웨이팅 자동 만료/호출 정책"을 붙일 수 있는 기술적 방향은 이미 잡혀 있다.

---

## 3. Risks & Vulnerabilities

아래 항목들은 우선순위가 높은 순서대로 정리했다.

### 3-1. DTO Validation 실패가 공통 에러 포맷으로 안전하게 처리되지 않을 가능성이 높음

가장 큰 문제는 `@Valid`는 Controller에 적용되어 있지만, `MethodArgumentNotValidException`을 처리하는 핸들러가 `GlobalExceptionHandler`에 없다는 점이다.

- `@Valid` 사용 위치:
  - `be/Freeline/src/main/java/com/freeline/domain/eventadmin/controller/EventAdminController.java:30-31`
- 그러나 핸들러에는 `MethodArgumentNotValidException` 처리 메서드가 없음:
  - `be/Freeline/src/main/java/com/freeline/common/error/exception/handler/GlobalExceptionHandler.java:32-147`
- 반면 `LoggingUtils`에는 해당 예외 전용 로깅 메서드가 이미 존재함:
  - `be/Freeline/src/main/java/com/freeline/common/util/LoggingUtils.java:32-48`

이 상태에서는 잘못된 요청 본문이 들어왔을 때 기대한 `BaseResponse.fail(ErrorResponse)` 형식 대신, 일반 예외 핸들러로 흘러가 500 계열 응답으로 처리되거나 필드 단위 검증 메시지가 유실될 가능성이 있다. 즉, 문서가 요구한 "1단계 DTO Validation"은 선언되어 있지만, 실제 API 사용자 경험과 에러 계약은 아직 완성되지 않았다.

### 3-2. `schema.sql`은 존재하지만 PostgreSQL에서 자동 실행된다는 보장이 없음

`application.yml`에는 다음만 설정되어 있다.

- `spring.jpa.defer-datasource-initialization: true`
  - 근거: `be/Freeline/src/main/resources/application.yml:1-3`

하지만 `spring.sql.init.mode=always`가 없다. Spring Boot에서 외부 DB(PostgreSQL) 사용 시 `schema.sql`이 항상 실행되는 것은 아니므로, 현재처럼 PostgreSQL을 로컬 기본 DB로 두는 구조에서는 스키마 파일이 실제로 적용되지 않을 수 있다.

- 스키마 파일 존재:
  - `be/Freeline/src/main/resources/ddl/schema.sql`
- 그런데 설정 파일에는 SQL 초기화 모드가 없음:
  - `be/Freeline/src/main/resources/application.yml:1-45`

즉, "sql 포함" 요구는 파일 존재 기준으로는 충족하지만, 운영 관점에서는 DB 초기화 경로가 불명확하다.

### 3-3. `Freeline.md` 요구사항인 `spring.jpa.open-in-view: false`가 설정되어 있지 않음

문서에는 OSIV 비활성화를 명시하고 있다. 그러나 실제 `application.yml`에는 관련 설정이 없다.

- 문서 요구:
  - `be/Freeline/Freeline.md`의 Database 섹션
- 실제 설정:
  - `be/Freeline/src/main/resources/application.yml:1-45`

초기에는 문제를 드러내지 않을 수 있지만, 도메인이 늘어나면 Controller 직전/직후 지연 로딩에 의존하는 코드가 생길 수 있고, 이는 성능 및 N+1 문제로 이어질 가능성이 있다.

### 3-4. 코드와 스키마 사이의 무결성 제약이 완전히 일치하지 않음

`EventAdmin` 엔티티는 `email`에 `unique = true`를 선언하고 있다.

- 엔티티:
  - `be/Freeline/src/main/java/com/freeline/domain/eventadmin/entity/EventAdmin.java:30`

하지만 `schema.sql`의 `event_admins` 테이블에는 이메일 UNIQUE 제약이 보이지 않는다.

- 스키마:
  - `be/Freeline/src/main/resources/ddl/schema.sql:2-9`

이 경우 다음 리스크가 생긴다.

- JPA가 스키마를 직접 생성하는 환경과 `schema.sql`로 초기화하는 환경의 동작이 달라질 수 있다.
- 서비스 레이어에서 중복 검사 후 동시성 상황이 발생하면 DB 레벨에서 마지막 방어선을 제공하지 못할 수 있다.

즉, 애플리케이션 검증과 DB 무결성 제약이 아직 완전히 맞물리지 않았다.

### 3-5. 대기열/노쇼 자동 만료 요구사항은 아직 "기술 준비만 된 상태"이며 실제 설계가 없음

프로젝트 소개에는 QR 체크인, 노쇼 자동 만료, 실시간 호출 등이 포함되어 있고, 리뷰 기준에도 Redis TTL vs 스케줄러 선택을 고려하라고 되어 있다. 하지만 현재 코드에는 다음만 있다.

- Redis dependency
  - `be/Freeline/build.gradle:33-35`
- 스케줄링 활성화
  - `be/Freeline/src/main/java/com/freeline/FreelineApplication.java:9`
- 대기열 관련 SQL 테이블
  - `be/Freeline/src/main/resources/ddl/schema.sql:125-139`

반면 실제로는 아래가 모두 없다.

- Waiting 상태 전이 모델
- TTL 키 설계
- 만료 이벤트 처리 전략
- 호출 유효시간 초과 처리
- defer 횟수 초과 처리
- no-show 배치 또는 keyspace listener

즉, 가장 중요한 제품 가치 중 하나인 웨이팅 자동화는 아직 구조 수준의 흔적만 있고, 비즈니스 로직으로는 시작되지 않았다.

### 3-6. 도메인 확장 대비 테스트가 사실상 비어 있음

현재 테스트 파일은 `FreelineApplicationTests` 하나뿐이며, 컨텍스트 로드 테스트만 존재한다.

- 근거:
  - `be/Freeline/src/test/java/com/freeline/FreelineApplicationTests.java`

문서에서는 Service 단위 테스트, 통합 테스트, Given-When-Then, 한글 메서드명을 요구하고 있는데 아직 어떤 도메인도 이를 충족하지 않는다. 지금 상태에서 도메인 수가 늘어나면 회귀 검증이 거의 불가능하다.

### 3-7. 현재 구현된 도메인이 전체 스키마에 비해 너무 적어 구조 검증이 충분하지 않음

`schema.sql`에는 이벤트, 부스, 방문자, 웨이팅, 정책 등 여러 테이블이 있지만, 실제 Java 도메인은 `eventadmin`만 존재한다.

- 구현된 domain 패키지 파일:
  - `be/Freeline/src/main/java/com/freeline/domain/eventadmin/...`

이 말은 현재 구조가 "한 개의 단순 생성 API"에서는 깔끔해 보이지만, 실제 핵심 도메인인 Event/Booth/Visitor/Waiting까지 늘어났을 때도 같은 일관성이 유지될지는 아직 검증되지 않았다는 뜻이다.

### 3-8. 세부 컨벤션 미준수 지점이 소수 존재함

심각도는 낮지만 정리할 필요가 있다.

- Repository 메서드 파라미터에 `final`이 없다.
  - `be/Freeline/src/main/java/com/freeline/domain/eventadmin/repository/EventAdminRepository.java:11-13`
- 문서상 읽기 전용 조회 메서드에는 `@Transactional(readOnly = true)`를 권장하지만, 아직 조회 API 자체가 없다.
- `EventAdminCreateReqDto.name`은 길이 제한만 있고 `@NotBlank`가 없어 빈 문자열 허용 여부가 명확하지 않다.
  - `be/Freeline/src/main/java/com/freeline/domain/eventadmin/dto/request/EventAdminCreateReqDto.java:22-24`

이 항목들은 치명적 버그는 아니지만, 규칙 문서 기반 개발을 하려면 초기에 맞춰 두는 편이 낫다.

---

## 4. Action Items

아래 작업은 우선순위와 구현 순서를 고려해 정리했다.

### 4-1. 공통 예외 처리부터 보완

가장 먼저 해야 할 작업은 Validation 예외를 명시적으로 처리하는 것이다.

필수 작업:

1. `GlobalExceptionHandler`에 `MethodArgumentNotValidException` 핸들러 추가
2. `LoggingUtils.logValidationException()` 호출 연결
3. `BindingResult`의 필드 오류를 `ErrorResponse.errors`에 담아 반환
4. 잘못된 DTO 요청에 대해 400 응답이 `BaseResponse.fail(...)` 형식으로 나가는지 테스트 추가

이 작업이 끝나야 Controller의 `@Valid`가 실제로 의미를 가진다.

### 4-2. DB 초기화 전략을 명확히 결정

현재는 JPA 생성과 `schema.sql` 초기화 경로가 섞여 보인다. 둘 중 하나를 명확히 선택해야 한다.

권장 방향:

1. 개발 초기에는 `schema.sql`을 확실히 사용할지 결정
2. 사용할 경우 `spring.sql.init.mode=always`와 스크립트 위치를 명확히 설정
3. 사용하지 않을 경우 `ddl` 폴더의 스키마를 문서용으로 둘지, Flyway/Liquibase로 옮길지 결정
4. 엔티티 제약과 SQL 제약을 1:1로 맞춤

특히 `event_admins.email`은 DB UNIQUE 제약을 반드시 맞춰야 한다.

### 4-3. 설정 파일을 `Freeline.md` 기준에 맞게 정리

우선 반영할 항목:

1. `spring.jpa.open-in-view: false` 추가
2. 필요한 경우 `ddl-auto`, SQL init, logging level 정책을 프로파일별로 분리
3. 로컬/운영 프로파일 차이를 `application-local.yml`, `application-live.yml`로 분리 검토

현재처럼 단일 `application.yml`에 모든 설정이 섞여 있으면 이후 인프라와 도메인이 커질수록 관리가 어려워진다.

### 4-4. `eventadmin` 도메인의 기본 조회/수정/예외 흐름까지 닫기

지금은 생성(Create)만 있다. 최소한 아래까지 있어야 도메인 패턴이 검증된다.

1. 관리자 단건 조회 API
2. 이메일 기준 조회 로직 또는 로그인 대비 조회 로직
3. 이름/비밀번호 수정 API
4. `ADMIN_NOT_FOUND`를 실제로 사용하는 조회/수정 로직
5. 조회 메서드에 `@Transactional(readOnly = true)` 적용

현재는 `ADMIN_NOT_FOUND`가 선언되어 있지만 실제 사용 지점이 없다.

### 4-5. 핵심 비즈니스 도메인 구현 우선순위를 재정렬

Freeline의 실제 가치가 웨이팅/호출/입장 처리에 있다면, 다음 순서로 도메인을 확장하는 것이 합리적이다.

1. `event`
2. `booth`
3. `visitor`
4. `waiting`
5. `policy`

이 순서가 필요한 이유:

- `eventadmin`만으로는 제품 기능이 거의 없다.
- `waiting` 도메인이 들어와야 Redis TTL, 스케줄링, 상태 전이 설계를 검증할 수 있다.
- `policy`가 들어와야 자동 만료/호출 유효시간을 데이터 기반으로 제어할 수 있다.

### 4-6. 웨이팅 자동 만료 전략을 먼저 문서화한 뒤 구현

리뷰 기준 6번은 단순 구현보다 설계 선택이 중요하다. 아래 중 하나를 명확히 정해야 한다.

선택지 A. Redis TTL 중심

- 호출 시점마다 `waiting:{id}:call-expire` 형태의 키 저장
- TTL 만료 이벤트를 받아 WAITING/NOSHOW 상태 전환
- 장점: 실시간성이 좋고 개별 타이머 관리가 쉬움
- 주의점: Redis keyspace notification, 재기동 복구 전략 필요

선택지 B. Scheduler 중심

- DB에 `called_at`, `call_valid_time`을 기준으로 주기 배치 실행
- 장점: 구현 단순, 복구 쉬움
- 주의점: 실시간성은 TTL보다 떨어짐

권장안:

- 초기 버전은 Scheduler 기반으로 먼저 구현
- 트래픽/실시간성 요구가 커지면 Redis TTL 또는 혼합 방식으로 확장

현재 프로젝트는 `@EnableScheduling`이 이미 활성화되어 있으므로, MVP 단계에서는 스케줄러 기반이 가장 현실적이다.

### 4-7. 테스트 체계를 최소 기준까지 올릴 것

즉시 추가해야 하는 테스트:

1. `EventAdminServiceTest`
   - 관리자 생성 성공
   - 이메일 중복 실패
2. `EventAdminController` 또는 통합 테스트
   - DTO Validation 실패 시 400 반환
   - 정상 생성 시 201 반환
3. `GlobalExceptionHandler` 검증
   - `MethodArgumentNotValidException` 응답 포맷 확인
4. 이후 Waiting 도메인 추가 시 상태 전이 테스트

테스트가 들어와야 이후 도메인 확장 시 규칙 문서 준수 여부를 자동으로 검증할 수 있다.

### 4-8. 코딩 컨벤션 정리

마지막으로 아래는 빠르게 정리 가능한 정비 작업이다.

1. Repository 인터페이스 파라미터에도 `final` 적용 여부를 팀 규칙으로 통일
2. DTO 필드 필수/선택 정책을 명확히 정의
3. ErrorCode 메시지 문구 점검
   - 예: `ADMIN_NOT_FOUND` 메시지가 현재 "회원을 찾을 수 없습니다."로 되어 있는데, 관리자 도메인 문맥과 완전히 일치하는지 재검토 필요
4. 도메인별 README 또는 package-level 문서 추가 검토

---

## 결론

현재 Freeline 백엔드는 "방향이 맞는 초기 스켈레톤"이다. `eventadmin` 기준으로는 계층 구조, DTO/Converter 분리, 공통 응답, 비즈니스 예외 사용 등 핵심 골격이 이미 잘 잡혀 있다. 그러나 실제 제품 개발을 본격화하기 전에 다음 세 가지는 반드시 먼저 정리해야 한다.

1. DTO Validation 예외 처리 보강
2. DB 초기화 전략 및 엔티티-스키마 정합성 정리
3. Waiting/No-show 자동 만료 로직의 설계 확정

즉, "뼈대 품질은 양호하지만 운영 가능한 기본기와 핵심 도메인 로직은 아직 미완성"이라는 평가가 가장 적절하다.
