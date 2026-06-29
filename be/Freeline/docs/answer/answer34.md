# EventController JWT 추출 패턴 리팩토링 결과 보고서

## 1. 작업 개요

`docs\prompt\prompt34.md`의 지시에 따라 `EventController`에서 임시 헤더 `@RequestHeader("X-Event-Admin-Id")`를 전부 제거하고, 프로젝트 표준인 JWT 기반 `Authentication authentication` 패턴으로 리팩토링했다.

이번 작업의 핵심 목표는 아래 3가지였다.

1. `EventController`의 모든 엔드포인트에서 `X-Event-Admin-Id` 제거
2. `authentication.getName()` 기반 ID 추출 패턴으로 통일
3. `EventService`의 메서드 시그니처는 그대로 유지

프롬프트의 금지사항에 따라 `auth`, `config` 패키지와 타 도메인 파일은 수정하지 않았고, 실제 수정 대상은 `EventController.java` 한 파일뿐이다.

---

## 2. 실제 변경 내용

### 2-1. 공통 변경 규칙

기존:

```java
public ResponseEntity<?> doSomething(
        @RequestHeader("X-Event-Admin-Id") final Long eventAdminId,
        ...
)
```

변경:

```java
public ResponseEntity<?> doSomething(
        final Authentication authentication,
        ...
)
```

그리고 각 메서드 내부에서 아래 헬퍼를 통해 ID를 추출하도록 통일했다.

```java
private Long extractId(final Authentication authentication) {
    return Long.valueOf(authentication.getName());
}
```

### 2-2. 엔드포인트별 적용 범위

아래 7개 API에 동일 패턴을 적용했다.

1. `POST /api/v1/events`
2. `GET /api/v1/events`
3. `GET /api/v1/events/{eventId}`
4. `GET /api/v1/events/{eventId}/dashboard`
5. `PATCH /api/v1/events/{eventId}`
6. `PUT /api/v1/events/{eventId}/policies`
7. `DELETE /api/v1/events/{eventId}`

### 2-3. 전체 행사 목록 조회 API 특별 확인

프롬프트에서 별도 주의사항으로 언급한 `GET /api/v1/events`도 동일하게 `extractId(authentication)`로 뽑은 `eventAdminId`를 기존 서비스 메서드 `eventService.getEvents(eventAdminId, status, page, size)`에 그대로 전달하도록만 맞췄다.

즉, 현재 서비스 내부의 "실제 조회 쿼리가 eventAdminId로 필터링되지 않는 문제"는 이번 작업 범위에 포함하지 않았고, 컨트롤러 리팩토링만 수행했다.

---

## 3. 리팩토링 완료 코드

아래는 리팩토링이 완료된 `EventController.java` 전체 코드다.

```java
package com.freeline.domain.event.controller;

import jakarta.validation.Valid;

import org.springframework.data.domain.Page;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import lombok.RequiredArgsConstructor;

import com.freeline.common.response.BaseResponse;
import com.freeline.common.response.PageResponse;
import com.freeline.common.util.ResponseUtils;
import com.freeline.domain.event.dto.request.EventCreateReqDto;
import com.freeline.domain.event.dto.request.EventPolicyReqDto;
import com.freeline.domain.event.dto.request.EventUpdateReqDto;
import com.freeline.domain.event.dto.response.EventDashboardResDto;
import com.freeline.domain.event.dto.response.EventDeleteResDto;
import com.freeline.domain.event.dto.response.EventDetailResDto;
import com.freeline.domain.event.dto.response.EventListResDto;
import com.freeline.domain.event.dto.response.EventPolicyResDto;
import com.freeline.domain.event.dto.response.EventResDto;
import com.freeline.domain.event.dto.response.EventUpdateResDto;
import com.freeline.domain.event.service.EventService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;

@Tag(name = "Event", description = "행사 관리 API")
@RestController
@RequestMapping("/api/v1/events")
@RequiredArgsConstructor
public class EventController {

    private final EventService eventService;

    @Operation(summary = "행사 생성", description = "주최자가 신규 행사를 생성합니다.")
    @PostMapping
    public ResponseEntity<BaseResponse<EventResDto>> createEvent(
            final Authentication authentication,
            @Valid @RequestBody final EventCreateReqDto request
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventResDto response = eventService.createEvent(eventAdminId, request);
        return ResponseUtils.created(response);
    }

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

    @Operation(summary = "행사 상세 조회", description = "주최자가 본인이 관리하는 행사 상세 정보를 조회합니다.")
    @GetMapping("/{eventId}")
    public ResponseEntity<BaseResponse<EventDetailResDto>> getEventDetail(
            final Authentication authentication,
            @PathVariable final Long eventId,
            @RequestParam(required = false, defaultValue = "false") final Boolean includeBooths
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventDetailResDto response = eventService.getEventDetail(eventAdminId, eventId, includeBooths);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "행사 운영 대시보드 조회", description = "실시간 행사 운영 현황 대시보드를 조회합니다.")
    @GetMapping("/{eventId}/dashboard")
    public ResponseEntity<BaseResponse<EventDashboardResDto>> getEventDashboard(
            final Authentication authentication,
            @PathVariable final Long eventId
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventDashboardResDto response = eventService.getEventDashboard(eventAdminId, eventId);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "행사 수정", description = "행사 정보와 상태를 부분 수정합니다.")
    @PatchMapping("/{eventId}")
    public ResponseEntity<BaseResponse<EventUpdateResDto>> updateEvent(
            final Authentication authentication,
            @PathVariable final Long eventId,
            @RequestParam(required = false, defaultValue = "false") final Boolean validateOnly,
            @RequestBody final EventUpdateReqDto request
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventUpdateResDto response = eventService.updateEvent(eventAdminId, eventId, validateOnly, request);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "행사 운영 정책 설정 및 수정", description = "행사의 대기열 운영 기본 정책을 생성하거나 수정합니다.")
    @PutMapping("/{eventId}/policies")
    public ResponseEntity<BaseResponse<EventPolicyResDto>> upsertEventPolicy(
            final Authentication authentication,
            @PathVariable final Long eventId,
            @Valid @RequestBody final EventPolicyReqDto request
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventPolicyResDto response = eventService.upsertEventPolicy(eventAdminId, eventId, request);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "행사 삭제", description = "행사를 삭제합니다.")
    @DeleteMapping("/{eventId}")
    public ResponseEntity<BaseResponse<EventDeleteResDto>> deleteEvent(
            final Authentication authentication,
            @PathVariable final Long eventId,
            @RequestParam(required = false, defaultValue = "false") final Boolean cascade
    ) {
        final Long eventAdminId = extractId(authentication);
        final EventDeleteResDto response = eventService.deleteEvent(eventAdminId, eventId, cascade);
        return ResponseUtils.ok(response);
    }

    private Long extractId(final Authentication authentication) {
        return Long.valueOf(authentication.getName());
    }
}
```

---

## 4. EventService 수정 여부

`EventService.java`는 수정하지 않았다.

이유는 아래와 같다.

1. 프롬프트에서 `EventService`의 기존 메서드 시그니처를 최대한 보존하라고 명시했다.
2. 현재 서비스 메서드들은 이미 `Long eventAdminId`를 파라미터로 받고 있어서, 컨트롤러에서 `extractId(authentication)` 결과만 전달하면 된다.
3. 이번 작업은 보안 추출 패턴 리팩토링이지, 비즈니스 로직 수정 작업이 아니다.

따라서 별도의 서비스 코드 스니펫은 없다.

---

## 5. 검증 결과

리팩토링 후 아래 명령으로 컴파일 검증을 수행했다.

```bash
.\gradlew.bat compileJava
```

실행 결과:

- `BUILD SUCCESSFUL`
- `EventController` 시그니처 변경으로 인한 컴파일 오류 없음
- `EventService`와의 연동도 기존 방식대로 정상 유지

참고로 최초에 `gradlew compileJava`를 실행했을 때는 PowerShell에서 `gradlew` 명령을 직접 인식하지 못해 실패했고, 이후 Windows 환경에 맞게 `.\gradlew.bat compileJava`로 다시 실행해 정상 검증했다. 이는 코드 문제는 아니고 실행 방식 차이였다.

---

## 6. 최종 결론

이번 작업으로 `EventController`는 프로젝트 표준과 일치하게 정리되었다.

- `X-Event-Admin-Id` 임시 헤더 완전 제거
- 모든 엔드포인트에서 `Authentication authentication` 패턴 사용
- `extractId(authentication)` 헬퍼 추가로 중복 제거
- `EventService` 메서드 시그니처 보존
- `auth`, `config`, 타 도메인 미수정

즉, `WaitingController`에서 확립한 JWT 기반 컨트롤러 패턴이 이제 `EventController`에도 동일하게 적용되었다.
