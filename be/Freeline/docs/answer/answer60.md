# prompt60 결과 보고서

## 1. 작업 개요

이번 작업의 목표는 전체 행사 목록 조회 API인 `GET /api/v1/events`가 더 이상 시스템의 모든 행사를 반환하지 않고,  
JWT 인증 정보에 들어 있는 `eventAdminId` 기준으로 "해당 관리자가 직접 생성한 행사 목록만" 조회하도록 로직을 변경하는 것이었습니다.

프롬프트 요구사항에 따라 아래 3개 계층을 수정했습니다.

- `EventController`
- `EventService`
- `EventRepository`

추가로, `EventService.getEvents(...)`의 메서드 시그니처가 다시 변경되었기 때문에 실제 테스트 실행까지 맞추기 위해  
`EventServiceTest`의 관련 호출부와 mock 검증도 함께 업데이트했습니다.

---

## 2. 수정한 파일

- `src/main/java/com/freeline/domain/event/controller/EventController.java`
- `src/main/java/com/freeline/domain/event/service/EventService.java`
- `src/main/java/com/freeline/domain/event/repository/EventRepository.java`
- `src/test/java/com/freeline/domain/event/service/EventServiceTest.java`

---

## 3. 요구사항별 반영 내용

### 3-1. EventController.java

`getEvents(...)` 메서드에서 `Authentication authentication` 매개변수는 이미 존재하고 있었지만,  
이전 리팩토링에서 더 이상 사용하지 않도록 바뀌어 있었습니다.

이번에는 이를 다시 실제로 사용하도록 복구했습니다.

- `extractId(authentication)` 호출
- `eventAdminId` 추출
- `eventService.getEvents(eventAdminId, status, page, size)` 형태로 첫 번째 인자로 전달

즉, 컨트롤러는 인증된 사용자의 ID를 서비스 계층으로 넘기는 책임을 다시 갖게 되었습니다.

### 3-2. EventRepository.java

기존에는 아래 메서드만 있었습니다.

```java
Page<Event> findAllByStatus(EventStatus status, Pageable pageable);
```

이 구조로는 특정 관리자 기준 필터링이 불가능하므로, Spring Data JPA 네이밍 규칙에 맞춰 아래 메서드를 추가했습니다.

```java
Page<Event> findAllByEventAdminId(Long eventAdminId, Pageable pageable);
Page<Event> findAllByEventAdminIdAndStatus(Long eventAdminId, EventStatus status, Pageable pageable);
```

이제 `ALL` 조회와 상태별 조회 모두 관리자 ID를 기반으로 필터링할 수 있습니다.

### 3-3. EventService.java

`getEvents(...)` 메서드 시그니처에 `Long eventAdminId`를 다시 추가했습니다.

변경 전:

```java
getEvents(String status, int page, int size)
```

변경 후:

```java
getEvents(Long eventAdminId, String status, int page, int size)
```

분기 로직도 다음과 같이 바뀌었습니다.

- `status == "ALL"`이면 `findAllByEventAdminId(...)` 호출
- 특정 상태가 들어오면 `findAllByEventAdminIdAndStatus(...)` 호출

즉, 모든 조회 경로가 이제 관리자 ID를 기준으로 제한됩니다.

---

## 4. 최종 코드

## 4-1. EventRepository.java

```java
package com.freeline.domain.event.repository;

import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;

import com.freeline.domain.event.entity.Event;
import com.freeline.domain.event.entity.EventStatus;

public interface EventRepository extends JpaRepository<Event, Long> {

    Page<Event> findAllByEventAdminId(final Long eventAdminId, final Pageable pageable);

    Page<Event> findAllByEventAdminIdAndStatus(final Long eventAdminId, final EventStatus status, final Pageable pageable);

    Page<Event> findAllByStatus(final EventStatus status, final Pageable pageable);
}
```

## 4-2. EventService.java의 getEvents 메서드

```java
@Transactional(readOnly = true)
public Page<EventListResDto> getEvents(
        final Long eventAdminId,
        final String status,
        final int page,
        final int size
) {
    final Pageable pageable = PageRequest.of(page, size, Sort.by(Sort.Direction.DESC, "createdAt"));
    final Page<Event> eventPage;

    if ("ALL".equalsIgnoreCase(status)) {
        eventPage = eventRepository.findAllByEventAdminId(eventAdminId, pageable);
    } else {
        final EventStatus eventStatus = parseEventStatus(status);
        eventPage = eventRepository.findAllByEventAdminIdAndStatus(eventAdminId, eventStatus, pageable);
    }

    return eventPage.map(EventConverter::toEventListResDto);
}
```

## 4-3. EventController.java의 getEvents 메서드

```java
@Operation(summary = "전체 행사 목록 조회", description = "최신 생성일 기준으로 전체 행사 목록을 조회합니다.")
@GetMapping
public ResponseEntity<PageResponse<EventListResDto>> getEvents(
        final Authentication authentication,
        @RequestParam(defaultValue = "ALL") final String status,
        @RequestParam(defaultValue = "0") final int page,
        @RequestParam(defaultValue = "10") final int size
) {
    final Long eventAdminId = extractId(authentication);
    final Page<EventListResDto> response = eventService.getEvents(eventAdminId, status, page, size);
    return ResponseUtils.page(response);
}
```

---

## 5. 테스트 코드 보정 내용

프롬프트의 직접 수정 대상은 아니었지만, `EventService.getEvents(...)` 시그니처가 다시 바뀌었기 때문에  
`EventServiceTest`도 그대로 두면 `test` 단계에서 깨질 수 있습니다.

그래서 아래 항목을 함께 수정했습니다.

- `eventService.getEvents("ALL", 0, 10)` -> `eventService.getEvents(100L, "ALL", 0, 10)`
- `eventService.getEvents("OPEN", 0, 10)` -> `eventService.getEvents(100L, "OPEN", 0, 10)`
- `eventService.getEvents("INVALID", 0, 10)` -> `eventService.getEvents(100L, "INVALID", 0, 10)`
- `findAll(pageable)` mock -> `findAllByEventAdminId(100L, pageable)` mock
- `findAllByStatus(...)` mock -> `findAllByEventAdminIdAndStatus(100L, ..., pageable)` mock

즉, 테스트도 실제 비즈니스 요구사항과 동일하게 "관리자 기준 조회"를 전제로 검증하도록 맞췄습니다.

---

## 6. 검증 결과

프롬프트에서 요구한 변경을 반영한 뒤, 아래 명령으로 스타일 및 테스트를 확인했습니다.

```bash
./gradlew checkstyleMain checkstyleTest test --tests com.freeline.domain.event.service.EventServiceTest
```

결과:

- `BUILD SUCCESSFUL`
- `checkstyleMain` 통과
- `checkstyleTest` 통과
- `EventServiceTest` 통과

추가로 실행 로그에는 아래와 같은 기존 경고가 한 줄 있었지만, 이번 작업과 직접 관련된 실패는 아니었습니다.

```text
Note: ... JwtProvider.java uses or overrides a deprecated API.
```

---

## 7. 정리

이번 작업으로 `GET /api/v1/events`는 더 이상 전체 행사를 반환하지 않고,  
인증된 관리자가 생성한 행사만 조회하도록 백엔드 조회 경로가 정리되었습니다.

핵심 변경 사항은 아래와 같습니다.

- 컨트롤러가 인증 객체에서 `eventAdminId`를 추출해 서비스로 전달
- 서비스가 관리자 기준 레포지토리 메서드를 호출하도록 변경
- 레포지토리가 관리자 ID와 상태를 조합한 조회 메서드를 제공
- 관련 테스트도 동일한 기준으로 보정

즉, 프롬프트의 비즈니스 요구사항인 "관리자별 행사 목록 조회 필터"는 반영 완료되었고,  
Checkstyle 및 서비스 테스트까지 통과한 상태입니다.
