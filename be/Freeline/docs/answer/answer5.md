# Prompt5 수행 결과 보고서

행사 목록 조회 API 구현 및 단위 테스트 작성이 완료되었습니다.

## 1. 사전 판단

이번 프롬프트에서 제안한 방향인 "실제 Docker PostgreSQL/Redis 통합 테스트 대신 Mockito 기반 단위 테스트를 우선 작성한다"는 판단은 현재 팀 상황에서 타당하다.

타당한 이유는 다음과 같다.

1. 현재 프로젝트는 6명이 동시에 작업 중이며, 공용 Docker DB/Redis 상태에 테스트가 의존하면 부작용이 생기기 쉽다.
2. 이번 작업의 핵심은 `EventService`의 생성/조회 비즈니스 로직과 변환 로직 검증이므로, Repository를 Mock 처리해도 핵심 분기 검증이 가능하다.
3. `Freeline.md`에서도 서비스 단위 테스트는 Mockito 기반으로 작성하도록 안내하고 있다.

다만 더 나은 보완 방법도 있다.

- 현재 단계: Mockito 기반 단위 테스트
- 이후 보완: Testcontainers 기반 Repository/통합 테스트

즉, 지금은 Mockito가 맞고, 나중에 CI 안정화나 로컬 개발 흐름이 정리되면 Testcontainers를 추가해 "JPA 쿼리 + DB 매핑 + 정렬"까지 검증하는 것이 더 좋다.

---

## 2. 이번 작업에서 반영한 내용

### Part 1. 이벤트 도메인 목록 조회 API 구현

`GET /api/v1/events` 요구사항에 맞춰 `event` 도메인 코드를 확장했다.

#### 1. `EventListResDto` 신규 생성

목록 응답 전용 DTO를 `record`로 생성했다.  
명세서의 응답 필드 7개만 포함했다.

- `eventId`
- `name`
- `startDate`
- `endDate`
- `status`
- `thumbnailImageUrl`
- `createdAt`

`thumbnailImageUrl`은 null 허용으로 유지했다.

#### 2. `EventRepository` 확장

상태 필터링용 메서드를 추가했다.

```java
Page<Event> findAllByStatus(final EventStatus status, final Pageable pageable);
```

정렬은 Repository 메서드명에 고정하지 않고, Service에서 `PageRequest + Sort.by(DESC, "createdAt")`로 주입하도록 구성했다.  
이 방식이 더 유연하고, `ALL`과 특정 상태 조회 모두에서 같은 정렬 규칙을 공유하기 쉽다.

#### 3. `EventConverter` 확장

`Event -> EventListResDto` 변환 메서드를 추가했다.

#### 4. `EventService` 확장

아래 목록 조회 로직을 추가했다.

- `status=ALL` 이면 전체 행사 조회
- 특정 상태값이면 `EventStatus`로 변환 후 상태 필터링 조회
- 기본 정렬은 `createdAt DESC`
- 반환 타입은 `Page<EventListResDto>`

추가로 잘못된 상태값이 들어오면 `EventException(ErrorCode.INVALID_INPUT)`을 던지도록 보완했다.  
이 부분은 프롬프트에 직접 쓰여 있지는 않지만, 그대로 두면 `Enum.valueOf(...)`가 500 에러를 유발할 수 있어 방어적으로 처리했다.

#### 5. `EventController` 확장

아래 엔드포인트를 추가했다.

- `GET /api/v1/events`

파라미터:

- `@RequestHeader("X-Event-Admin-Id") final Long eventAdminId`
- `@RequestParam(defaultValue = "ALL") final String status`
- `@RequestParam(defaultValue = "0") final int page`
- `@RequestParam(defaultValue = "10") final int size`

응답은 현재 공통 유틸 구조에 맞춰 `ResponseUtils.page(...)`를 사용했다.  
즉, 서비스는 `Page<EventListResDto>`를 반환하고, 컨트롤러에서 `PageResponse<EventListResDto>`로 감싸 반환한다.

이 선택 이유는 다음과 같다.

1. 현재 프로젝트에는 페이지 응답 전용 구조인 `PageResponse`가 이미 있다.
2. 목록 조회 API는 `page`, `size`를 받으므로 페이지 메타데이터가 함께 내려가는 편이 자연스럽다.
3. 클라이언트도 `content`, `page`, `totalPages`, `hasNext`를 같이 받는 편이 렌더링에 유리하다.

---

## 3. 단위 테스트 작성 결과

다음 테스트 파일을 신규 생성했다.

- `be/Freeline/src/test/java/com/freeline/domain/event/service/EventServiceTest.java`

### 작성한 테스트 케이스

#### 생성 로직

1. `행사_생성_성공`
   - 정상 요청으로 행사를 생성하면
   - `DRAFT` 상태와 생성 응답이 반환되는지 검증

2. `행사_생성_실패_종료일이_시작일보다_빠름`
   - `endDate < startDate`인 경우
   - `EventException`이 발생하는지 검증

#### 조회 로직

3. `행사_목록_조회_성공_ALL_상태`
   - `status=ALL`일 때
   - `findAll(pageable)`이 호출되고 DTO 변환 결과가 맞는지 검증

4. `행사_목록_조회_성공_상태_필터링`
   - `status=OPEN`일 때
   - `findAllByStatus(EventStatus.OPEN, pageable)` 호출 여부와 결과를 검증

5. `행사_목록_조회_실패_잘못된_상태값`
   - 잘못된 상태값이 들어오면
   - `EventException(ErrorCode.INVALID_INPUT)` 흐름으로 떨어지는지 검증

### 테스트 구현 방식

Mockito 기반 단위 테스트이므로 아래 원칙으로 작성했다.

- `@ExtendWith(MockitoExtension.class)`
- `@Mock EventRepository`
- `@InjectMocks EventService`
- DB 연결 없음
- Redis 연결 없음
- Fixture 데이터는 테스트 내부에서 직접 생성

즉, 요청하신 "mock 데이터 활용" 방향은 이번 작업에서 테스트 fixture 객체를 직접 만드는 방식으로 반영했다.

---

## 4. 구현 중 추가로 판단한 사항

### 1. Header `X-Event-Admin-Id`는 받되, 현재 조회 제한에는 사용하지 않음

명세상 "주최자 권한을 가진 사용자라면 본인 생성 여부와 관계없이 모든 행사를 조회 가능"이므로, 현재 목록 조회에서는 `eventAdminId`로 필터링하지 않았다.  
다만 인증 구조가 붙으면 이후 권한 확인 포인트로 사용할 수 있도록 Controller와 Service 시그니처에는 전달 구조를 유지했다.

### 2. 정렬은 Repository 메서드명보다 Pageable Sort가 적절함

`createdAt DESC`는 조회 공통 규칙이므로, Service에서 `PageRequest.of(page, size, Sort.by(DESC, "createdAt"))`로 통일했다.  
이 방식은 상태 필터링 유무와 상관없이 정렬 조건을 일관되게 유지할 수 있다.

### 3. 잘못된 상태값 처리 보완은 필요했다

프롬프트에는 명시되지 않았지만, `status=INVALID` 같은 입력이 오면 현재 구조에서는 서버 예외로 번질 수 있었다.  
그래서 공통 에러 체계와 맞도록 `ErrorCode.INVALID_INPUT`으로 보완했다.

---

## 5. 검증 결과

수행한 점검:

- 변경 파일 생성/수정 확인
- `git diff --check` 실행
- 서비스/컨트롤러/테스트 코드 정적 검토

확인 결과:

- 이번 작업으로 인한 명백한 코드 블록 오류는 정리했다.
- `git diff --check`의 실패 원인은 이번 작업이 아니라 기존 `application.yml`의 EOF blank line 경고였다.

실행하지 못한 항목:

- `.\gradlew.bat test`
- `.\gradlew.bat build`

실행 불가 이유:

- 현재 환경에 `JAVA_HOME`이 설정되어 있지 않아 Java/Gradle 실행이 불가능함

따라서 이번 결과는 "코드 반영 + 정적 점검 완료, 실행 검증은 미수행" 상태다.

---

## 6. 변경 및 생성된 파일 목록

### 수정된 파일

- `be/Freeline/src/main/java/com/freeline/domain/event/repository/EventRepository.java`
- `be/Freeline/src/main/java/com/freeline/domain/event/converter/EventConverter.java`
- `be/Freeline/src/main/java/com/freeline/domain/event/service/EventService.java`
- `be/Freeline/src/main/java/com/freeline/domain/event/controller/EventController.java`

### 신규 생성된 파일

- `be/Freeline/src/main/java/com/freeline/domain/event/dto/response/EventListResDto.java`
- `be/Freeline/src/test/java/com/freeline/domain/event/service/EventServiceTest.java`

---

## 7. 최종 요약

이번 작업으로 `GET /api/v1/events` 전체 행사 목록 조회 API가 `event` 도메인에 반영되었다.  
상태 필터링, 페이지네이션, 최신 생성일 역순 정렬, null 썸네일 허용, 페이지 응답 구조까지 포함해 구현했다.

또한 Docker DB/Redis에 의존하지 않는 Mockito 기반 `EventServiceTest`를 작성해, 생성 로직과 조회 로직의 핵심 분기를 검증할 수 있는 기반을 마련했다.

정리하면 다음 판단이 적절하다.

- 지금: Mockito 단위 테스트 방식은 타당하고 실용적이다.
- 다음 단계: Java 환경 설정 후 테스트 실행 검증
- 이후 확장: 필요 시 Testcontainers 기반 통합 테스트 추가
