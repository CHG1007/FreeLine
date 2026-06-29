# prompt39 작업 결과 보고서

## 1. 작업 개요

이번 작업은 `QR 스캔 등록` API의 방문자 식별 방식을 Request Body 기반 `visitorId` 직접 입력에서 JWT `Authentication` 기반 추출 방식으로 리팩토링하는 것이다.

기존 문제점은 다음과 같았다.

- [`QrScanReqDto.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/qr/dto/request/QrScanReqDto.java) 에 `visitorId`가 포함되어 있어, 클라이언트가 임의의 방문자 ID를 넣어 요청할 수 있었다.
- [`QrController.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/qr/controller/QrController.java) 의 `scanQr()`는 인증 객체를 사용하지 않았고, [`QrService.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/qr/service/QrService.java) 는 DTO에서 바로 `visitorId`를 읽고 있었다.
- 이미 `WaitingController`는 `Authentication` 기반으로 리팩토링되어 있는데, QR 도메인만 예외로 남아 있어 인증 체계가 일관되지 않았다.

이번 리팩토링에서는 기존 비즈니스 로직을 건드리지 않고, 오직 방문자 ID 주입 경로만 JWT 기반으로 바꿨다.

## 2. 변경 내용

### 2-1. `QrScanReqDto.java`

- `visitorId` 필드를 제거했다.
- 이제 클라이언트는 `qrCode`만 전송한다.
- 이에 따라 방문자 식별 정보는 요청 바디가 아니라 인증 토큰에서만 온다.

변경 후 요청 바디 예시는 다음과 같다.

```json
{
  "qrCode": "FREELINE|FRONT_QUEUE_ARRIVAL|v1|12|a5c0f343-5217-4694-9f96-b2f6110ff5bf"
}
```

### 2-2. `QrController.java`

- `scanQr()`에 `Authentication authentication` 파라미터를 추가했다.
- `Long visitorId = Long.valueOf(authentication.getName());` 로 JWT subject를 방문자 ID로 해석했다.
- 이후 `request`와 `visitorId`를 함께 서비스로 전달하도록 변경했다.

이로써 컨트롤러가 인증 컨텍스트에서 방문자 ID를 추출하고, 서비스는 추출된 값만 사용하게 됐다.

### 2-3. `QrService.java`

- `scanQr()` 메서드 시그니처를 `scanQr(final QrScanReqDto request, final Long visitorId)`로 변경했다.
- 기존 TODO 중 `visitor 인증이 붙으면 ... visitorId를 request body로 받지 않고 ...` 항목은 이미 반영되었으므로 제거했다.
- Redis lock key 생성, `CALLED` 상태 대기 조회, 로그 처리에서 모두 DTO의 `visitorId` 대신 컨트롤러에서 전달받은 `visitorId`를 사용하도록 변경했다.

중요한 점은 다음 로직은 그대로 유지했다는 것이다.

- QR payload 파싱 및 prefix 검증
- Redis lock 처리
- 활성 QR 조회
- `CALLED -> REGISTERED` 상태 전이
- 호출 만료 시간 검증
- `registeredAt` 기록
- 기존 예외 코드와 실패 응답 구조

## 3. 수정 코드

아래는 요구사항에 맞춰 실제 수정한 부분만 발췌한 코드다.

### `QrScanReqDto.java`

```java
package com.freeline.domain.qr.dto.request;

import jakarta.validation.constraints.NotBlank;

import lombok.Builder;

import io.swagger.v3.oas.annotations.media.Schema;

@Builder
public record QrScanReqDto(

        @Schema(description = "스캔한 QR payload 원문", example = "FREELINE|FRONT_QUEUE_ARRIVAL|v1|12|a5c0f343-5217-4694-9f96-b2f6110ff5bf")
        @NotBlank(message = "QR payload는 필수입니다.")
        String qrCode
) {
}
```

### `QrController.java`

```java
import org.springframework.security.core.Authentication;

@Operation(summary = "QR 스캔 등록", description = "사용자가 부스 QR을 스캔하면 호출 상태를 확인하고 앞큐 등록 상태로 변경합니다.")
@PostMapping("/scan")
public ResponseEntity<BaseResponse<QrScanResDto>> scanQr(
        @Valid @RequestBody final QrScanReqDto request,
        final Authentication authentication
) {
    final Long visitorId = Long.valueOf(authentication.getName());
    final QrScanResDto response = qrService.scanQr(request, visitorId);
    return ResponseUtils.ok(response);
}
```

### `QrService.java`

```java
public QrScanResDto scanQr(final QrScanReqDto request, final Long visitorId) {
    final QrPayloadDto payload = parsePayload(request.qrCode());
    validatePayloadPrefix(payload);

    final String lockKey = buildScanLockKey(payload.boothId(), visitorId);
    final Boolean locked = stringRedisTemplate.opsForValue().setIfAbsent(
            lockKey,
            "1",
            Duration.ofSeconds(qrProperties.scanLockSeconds())
    );

    if (!Boolean.TRUE.equals(locked)) {
        throw new QrException(ErrorCode.QR_SCAN_IN_PROGRESS);
    }

    try {
        final BoothQr boothQr = getActiveBoothQr(payload.boothId(), payload.qrKey());
        final BoothWaiting waiting = boothWaitingRepository
                .findFirstByBoothIdAndVisitorIdAndStatusOrderByCalledAtDesc(
                        payload.boothId(),
                        visitorId,
                        WaitingStatus.CALLED
                )
                .orElseThrow(() -> new QrException(ErrorCode.QR_WAITING_NOT_CALLED));

        validateWaitingCallWindow(waiting, payload.boothId());

        final String previousStatus = waiting.getStatus().name();
        waiting.updateStatus(WaitingStatus.REGISTERED);
        waiting.updateRegisteredAt(timeUtils.nowDateTime());

        log.info(
                "[QR] 스캔 등록 완료 {qrId: {}, boothId: {}, waitingId: {}, visitorId: {}}",
                boothQr.getId(),
                boothQr.getBoothId(),
                waiting.getId(),
                waiting.getVisitorId()
        );

        return QrConverter.toQrScanResDto(boothQr, waiting, previousStatus);
    } finally {
        stringRedisTemplate.delete(lockKey);
    }
}
```

## 4. 적용 효과

이번 변경으로 `QR 스캔 등록` API는 더 이상 클라이언트가 전달한 `visitorId`를 신뢰하지 않는다. 방문자 ID는 인증 토큰에서만 추출되므로, 다른 사용자의 ID를 임의로 넣어 도착 확인을 시도하는 취약점이 제거됐다.

또한 `WaitingController`와 동일한 인증 처리 패턴을 따르게 되어, API 계층 전반의 인증 방식 일관성도 개선됐다.

## 5. 검증 결과

- `.\gradlew.bat compileJava` 실행
- 컴파일 성공
- `QrController -> QrService` 호출부 시그니처 변경 반영 확인
- `QrScanReqDto`에서 `visitorId` 제거 확인

## 6. 참고 파일

- [`QrScanReqDto.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/qr/dto/request/QrScanReqDto.java)
- [`QrController.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/qr/controller/QrController.java)
- [`QrService.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/qr/service/QrService.java)
