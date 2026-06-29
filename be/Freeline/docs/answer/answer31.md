# Waiting 도메인 JWT 연동 리팩토링 결과 보고서

## 1. 작업 개요

`prompt31.md`의 지시에 따라 `Waiting` 도메인만 리팩토링했습니다.  
`auth` 패키지, `config` 패키지, `SecurityConfig`, `JwtProvider`, `JwtAuthenticationFilter` 등 보안 공통 레이어는 수정하지 않았습니다.

이번 작업의 목표는 다음 두 가지였습니다.

1. `WaitingController`의 모든 `@RequestHeader("X-Visitor-Id")`, `@RequestHeader("X-Booth-Id")` 제거
2. `AuthController`와 동일한 패턴으로 `Authentication authentication` + `authentication.getName()` 기반 ID 추출 방식으로 통일

결론적으로, **`WaitingController`만 수정했고 `WaitingService`는 수정하지 않았습니다.**

## 2. 실제 수행 내용

### 2-1. 컨트롤러 파라미터 패턴 통일

기존에는 방문자/부스 관리자 식별값을 모두 커스텀 헤더에서 직접 받았습니다.

- `createWaiting`, `cancelWaiting`, `postponeWaiting`, `exitWaiting`, `getMyWaitings`
  - 기존: `@RequestHeader("X-Visitor-Id")`
  - 변경: `Authentication authentication`
- `callNextWaiting`, `getBoothQueueDashboard`, `cancelWaitingByAdmin`, `admitWaiting`
  - 기존: `@RequestHeader("X-Booth-Id")`
  - 변경: `Authentication authentication`
- `getExpectedWaitingTime`
  - 기존: `@RequestHeader("X-Visitor-Id")`
  - 변경: `Authentication authentication`

### 2-2. ID 추출 헬퍼 추가

중복 제거와 코드 컨벤션 통일을 위해 `WaitingController` 내부에 아래 헬퍼를 추가했습니다.

```java
private Long extractId(final Authentication authentication) {
    return Long.valueOf(authentication.getName());
}
```

이 방식은 `AuthController`가 사용 중인 `authentication.getName()` 기반 패턴과 동일한 계열이며, 서비스 계층이 요구하는 `Long` 타입으로 안전하게 맞춰주는 역할을 합니다.

### 2-3. 관리자/방문자 구분 처리 방식

이번 리팩토링에서는 보안 레이어를 바꾸지 않고, **동일한 principal 값(String ID)을 어떤 서비스 메서드에 전달하느냐로 의미를 구분**했습니다.

- 방문자 API는 `extractId(authentication)` 결과를 `visitorId`로 사용
- 부스 관리자 API는 `extractId(authentication)` 결과를 `boothId`로 사용

즉, JWT 필터가 넣어준 `authentication.getName()` 값을 컨트롤러에서 기존 서비스 계약에 맞는 변수명으로만 구분해서 전달했습니다. 이 방식은 프롬프트가 요구한 "서비스 계층 원형 보존" 원칙에 부합합니다.

## 3. 수정 파일

- 수정됨: `be/Freeline/src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`
- 수정 없음: `be/Freeline/src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
- 수정 없음: `auth`, `config` 패키지 전체

## 4. 리팩토링 완료본 전체 코드

아래는 리팩토링이 완료된 `WaitingController.java` 전체 코드입니다.

```java
package com.freeline.domain.waiting.controller;

import org.springframework.http.ResponseEntity;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import lombok.RequiredArgsConstructor;

import com.freeline.common.response.BaseResponse;
import com.freeline.common.util.ResponseUtils;
import com.freeline.domain.waiting.dto.response.VisitorWaitingListResDto;
import com.freeline.domain.waiting.dto.response.WaitingAdmitResDto;
import com.freeline.domain.waiting.dto.response.WaitingCallResDto;
import com.freeline.domain.waiting.dto.response.WaitingCreateResDto;
import com.freeline.domain.waiting.dto.response.WaitingDashboardResDto;
import com.freeline.domain.waiting.dto.response.WaitingExitResDto;
import com.freeline.domain.waiting.dto.response.WaitingExpectedTimeResDto;
import com.freeline.domain.waiting.dto.response.WaitingPostponeResDto;
import com.freeline.domain.waiting.service.WaitingService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;

@Tag(name = "Waiting", description = "대기열 API")
@RestController
@RequestMapping("/api/v1")
@RequiredArgsConstructor
public class WaitingController {

    private final WaitingService waitingService;

    @Operation(summary = "대기 등록", description = "관람객이 특정 부스의 대기열에 등록합니다.")
    @PostMapping("/booths/{boothId}/waitings")
    public ResponseEntity<BaseResponse<WaitingCreateResDto>> createWaiting(
            @PathVariable final Long boothId,
            final Authentication authentication
    ) {
        final Long visitorId = extractId(authentication);
        final WaitingCreateResDto response = waitingService.createWaiting(boothId, visitorId);
        return ResponseUtils.created(response);
    }

    @Operation(summary = "다음 대기자 호출", description = "부스 관리자가 호출 가능한 다음 대기자를 앞큐로 이동시킵니다.")
    @PatchMapping("/booths/me/waitings/call")
    public ResponseEntity<BaseResponse<WaitingCallResDto>> callNextWaiting(
            final Authentication authentication
    ) {
        final Long boothId = extractId(authentication);
        final WaitingCallResDto response = waitingService.callNextWaiting(boothId);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "실시간 부스 대기열 현황 조회", description = "부스 관리자가 현재 부스의 활성 대기열 현황을 조회합니다.")
    @GetMapping("/booths/me/queue")
    public ResponseEntity<BaseResponse<WaitingDashboardResDto>> getBoothQueueDashboard(
            final Authentication authentication
    ) {
        final Long boothId = extractId(authentication);
        final WaitingDashboardResDto response = waitingService.getBoothQueueDashboard(boothId);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "대기 취소", description = "관람객이 자신의 대기 내역을 직접 취소합니다.")
    @DeleteMapping("/waitings/{waitingId}")
    public ResponseEntity<BaseResponse<Void>> cancelWaiting(
            @PathVariable final Long waitingId,
            final Authentication authentication
    ) {
        final Long visitorId = extractId(authentication);
        waitingService.cancelWaiting(waitingId, visitorId);
        return ResponseUtils.ok(null);
    }

    @Operation(summary = "관리자 대기 취소", description = "부스 관리자가 대기 또는 노쇼 대상을 취소 처리합니다.")
    @DeleteMapping("/waitings/{waitingId}/admin")
    public ResponseEntity<BaseResponse<Void>> cancelWaitingByAdmin(
            @PathVariable final Long waitingId,
            final Authentication authentication
    ) {
        final Long boothId = extractId(authentication);
        waitingService.cancelWaitingByAdmin(waitingId, boothId);
        return ResponseUtils.ok(null);
    }

    @Operation(summary = "대기 순번 미루기", description = "관람객이 자신의 대기 순번을 한 칸 뒤로 미룹니다.")
    @PatchMapping("/waitings/{waitingId}/postpone")
    public ResponseEntity<BaseResponse<WaitingPostponeResDto>> postponeWaiting(
            @PathVariable final Long waitingId,
            final Authentication authentication
    ) {
        final Long visitorId = extractId(authentication);
        final WaitingPostponeResDto response = waitingService.postponeWaiting(waitingId, visitorId);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "체험 입장 처리", description = "부스 관리자가 도착 확인이 끝난 대기를 입장 처리합니다.")
    @PatchMapping("/waitings/{waitingId}/admit")
    public ResponseEntity<BaseResponse<WaitingAdmitResDto>> admitWaiting(
            @PathVariable final Long waitingId,
            final Authentication authentication
    ) {
        final Long boothId = extractId(authentication);
        final WaitingAdmitResDto response = waitingService.admitWaiting(waitingId, boothId);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "이용 종료", description = "관람객이 체험을 마치고 퇴장 처리합니다.")
    @PatchMapping("/waitings/{waitingId}/exit")
    public ResponseEntity<BaseResponse<WaitingExitResDto>> exitWaiting(
            @PathVariable final Long waitingId,
            final Authentication authentication
    ) {
        final Long visitorId = extractId(authentication);
        final WaitingExitResDto response = waitingService.exitWaiting(waitingId, visitorId);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "내 대기 목록 조회", description = "관람객의 활성 대기 목록과 현재 대기 상태를 조회합니다.")
    @GetMapping("/visitors/me/waitings")
    public ResponseEntity<BaseResponse<VisitorWaitingListResDto>> getMyWaitings(
            final Authentication authentication
    ) {
        final Long visitorId = extractId(authentication);
        final VisitorWaitingListResDto response = waitingService.getMyWaitings(visitorId);
        return ResponseUtils.ok(response);
    }

    @Operation(summary = "부스 예상 대기 시간 조회", description = "특정 부스의 현재 대기 수와 예상 대기 시간을 조회합니다.")
    @GetMapping("/booths/{boothId}/waitings/expected-time")
    public ResponseEntity<BaseResponse<WaitingExpectedTimeResDto>> getExpectedWaitingTime(
            @PathVariable final Long boothId,
            final Authentication authentication
    ) {
        extractId(authentication);
        final WaitingExpectedTimeResDto response = waitingService.getExpectedWaitingTime(boothId);
        return ResponseUtils.ok(response);
    }

    private Long extractId(final Authentication authentication) {
        return Long.valueOf(authentication.getName());
    }
}
```

## 5. WaitingService 수정 여부

`WaitingService.java`는 **수정하지 않았습니다.**

이유는 다음과 같습니다.

1. 기존 서비스 메서드들은 모두 `Long visitorId`, `Long boothId`를 인자로 받는 구조로 이미 안정적으로 동작하고 있었습니다.
2. 이번 요구사항의 본질은 "ID를 어디서 받느냐"의 문제였고, 이는 컨트롤러에서 해결 가능한 범위였습니다.
3. 컨트롤러가 `Authentication -> authentication.getName() -> Long.valueOf()` 변환만 정확히 수행하면 서비스 계약은 그대로 유지됩니다.

따라서 프롬프트의 지침대로 **서비스 계층 원형을 최대한 보존**했습니다.

불가피하게 수정해야 할 `WaitingService` 코드는 없었으므로, 별도 스니펫도 없습니다.

## 6. 실행 및 검증 결과

수정 후 아래 명령으로 컴파일 검증을 수행했습니다.

```bash
./gradlew compileJava
```

실행 결과:

- `BUILD SUCCESSFUL`
- 컨트롤러 시그니처 변경 후에도 프로젝트는 정상 컴파일됨

즉, 이번 리팩토링은 적어도 컴파일 레벨에서는 기존 코드와 충돌하지 않음을 확인했습니다.

## 7. 최종 판단

이번 작업은 프롬프트 요구사항을 충족합니다.

- `WaitingController`의 모든 임시 `@RequestHeader` 제거 완료
- `Authentication authentication` 기반으로 통일 완료
- `authentication.getName()` -> `Long.valueOf()` 패턴 적용 완료
- 중복 제거용 `extractId()` 헬퍼 추가 완료
- `WaitingService` 원형 보존 완료
- `auth`, `config` 패키지 및 공통 보안 레이어 미수정 유지

다만 한 가지는 분명히 짚어둘 필요가 있습니다. 현재 구조는 JWT principal의 단일 ID 값을 "방문자 ID" 또는 "부스 ID"로 해석하는 전제를 그대로 사용합니다. 즉, 이번 작업은 **기존 프로젝트의 표준 패턴에 맞춘 안전한 컨트롤러 리팩토링**이지, 인증 모델 자체를 재설계한 것은 아닙니다. 프롬프트 범위 안에서는 이것이 가장 보수적이고 일관적인 처리입니다.
