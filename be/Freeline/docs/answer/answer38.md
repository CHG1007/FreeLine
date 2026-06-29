# QR 도착 확인 API 구현 분석 및 명세

## 구현 분석 리포트

- 실제 구현 위치: [`QrController.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/qr/controller/QrController.java), [`QrService.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/qr/service/QrService.java)
- 실제 Endpoint: `POST /api/v1/qr/scan`
- 상태 변경: 스캔한 QR payload를 파싱하고, 활성 QR 여부와 호출 유효 시간을 검증한 뒤, 해당 부스에서 `CALLED` 상태인 대기를 찾아 `REGISTERED`로 변경하고 `registeredAt`을 기록한다.
- 특이사항:
  - 최신 [`WaitingController.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/waiting/controller/WaitingController.java) 에는 `PATCH /api/v1/waitings/{waitingId}/check-in` 같은 도착 확인 API가 없다.
  - 실제 도착 확인 기능은 `waiting` 도메인이 아니라 `qr` 도메인에 구현되어 있다.
  - 이 API는 최근 `WaitingController` 리팩토링과 달리 아직 `Authentication` 파라미터를 사용하지 않는다.
  - 방문자 식별은 JWT에서 추출하지 않고 [`QrScanReqDto.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/qr/dto/request/QrScanReqDto.java) 의 `visitorId`를 Request Body로 받는다.
  - [`QrService.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/qr/service/QrService.java) 에도 `visitor 인증이 붙으면 scanQr()에서 visitorId를 request body로 받지 않고 인증 정보에서 추출하도록 변경` 이라는 TODO가 남아 있어, JWT 기반 전환이 아직 완료되지 않았음을 코드가 직접 보여준다.
  - 동일 방문자의 중복 스캔을 막기 위해 Redis lock(`qr:scan:lock:booth:{boothId}:visitor:{visitorId}`)을 사용한다.
  - 응답 DTO [`QrScanResDto.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/qr/dto/response/QrScanResDto.java) 는 `snake_case`가 아니라 기본 `camelCase`로 직렬화된다.

구현 흐름 요약

1. `QrController.scanQr()`가 `POST /api/v1/qr/scan` 요청을 받는다.
2. `QrService.scanQr()`에서 `qrCode`를 파싱해 `prefix`, `purpose`, `payloadVersion`, `boothId`, `qrKey`를 검증한다.
3. `boothId + visitorId` 기준 Redis lock을 건다. 이미 처리 중이면 `QR_SCAN_IN_PROGRESS`를 반환한다.
4. 해당 부스의 활성 QR과 `qrKey`가 일치하는지 확인한다. 없으면 `QR_NOT_FOUND`, 만료면 `QR_EXPIRED`다.
5. `boothId`와 `visitorId`에 해당하는 가장 최근 `CALLED` 대기를 조회한다. 없으면 `QR_WAITING_NOT_CALLED`다.
6. 호출 유효 시간을 검증한다. 만료되었으면 대기 상태를 `EXPIRED`로 바꾸고 `QR_WAITING_EXPIRED`를 반환한다.
7. 검증을 통과하면 대기 상태를 `REGISTERED`로 바꾸고 `registeredAt`을 기록한 뒤 성공 응답을 반환한다.

---

## [POST] QR 스캔 등록 (실제 구현 기준)

기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/qr/scan` |
| 설명 | 관람객이 부스 QR을 스캔하여 호출된 대기를 도착 확인(`REGISTERED`) 상태로 변경한다. |
| 접근 규칙 | 문서상 인증 헤더는 `Authorization`만 사용한다. 다만 현재 실제 구현은 `Authentication`을 받지 않으며, 방문자 식별은 Request Body의 `visitorId`로 처리한다. 또한 QR payload 형식, 활성 QR 존재 여부, 호출 상태 대기 존재 여부, 호출 유효 시간 충족 여부를 모두 만족해야 한다. |

Headers
```json
{
  "Authorization": "Bearer {access_token}"
}
```

Request

Path Variables  
없음

Request Body
```json
{
  "visitorId": 21,
  "qrCode": "FREELINE|FRONT_QUEUE_ARRIVAL|v1|12|a5c0f343-5217-4694-9f96-b2f6110ff5bf"
}
```

Request Body 필드 설명

| 필드명 | 타입 | 설명 |
|---|---|---|
| visitorId | Long | 도착 확인을 수행하는 방문자 ID |
| qrCode | String | 스캔한 QR payload 원문 |

Response

Success (200 OK)
```json
{
  "success": true,
  "data": {
    "qrId": 1,
    "boothId": 12,
    "waitingId": 100,
    "visitorId": 21,
    "previousStatus": "CALLED",
    "currentStatus": "REGISTERED",
    "registeredAt": "2026-03-19T10:05:00"
  },
  "error": null,
  "timestamp": "2026-03-19 10:05:00"
}
```

응답 필드 설명

| 필드명 | 타입 | 설명 |
|---|---|---|
| qrId | Long | 검증에 사용된 QR ID |
| boothId | Long | QR이 소속된 부스 ID |
| waitingId | Long | 상태가 변경된 대기 ID |
| visitorId | Long | 대기 소유 방문자 ID |
| previousStatus | String | 상태 변경 전 값. 정상 흐름에서는 `CALLED` |
| currentStatus | String | 상태 변경 후 값. 정상 흐름에서는 `REGISTERED` |
| registeredAt | LocalDateTime | 도착 확인 완료 시각 |

실제 동작 규칙

- QR payload는 `FREELINE|FRONT_QUEUE_ARRIVAL|v1|{boothId}|{qrKey}` 형식이어야 한다.
- 스캔 대상 QR은 해당 부스의 활성 QR이어야 하며, 만료되지 않아야 한다.
- 해당 방문자는 그 부스에서 `CALLED` 상태인 대기를 하나 이상 가지고 있어야 한다.
- `callExpiresAt`이 없으면 `calledAt + boothPolicy.callValidTime`으로 만료 시각을 계산하며, 정책값이 없거나 0 이하이면 기본 180초를 사용한다.
- 호출 유효 시간이 이미 지났으면 대기 상태를 `EXPIRED`로 변경한 뒤 실패 응답을 반환한다.
- 성공 시 응답 DTO는 [`QrScanResDto.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/qr/dto/response/QrScanResDto.java) 구조 그대로 `camelCase` 필드명으로 내려간다.

Fail
```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "BAD_REQUEST",
    "message": "호출 상태의 대기를 찾을 수 없습니다.",
    "method": "POST",
    "requestUri": "/api/v1/qr/scan",
    "errors": []
  },
  "timestamp": "2026-03-19 10:05:00"
}
```

주요 에러 코드

| 상태 코드 | 에러 코드명 | 설명 |
|---|---|---|
| 401 | INVALID_TOKEN | 인증 실패 또는 유효하지 않은 토큰 |
| 400 | INVALID_INPUT | `visitorId`, `qrCode` 누락 또는 타입 오류 등 요청 바디 검증 실패 |
| 400 | QR_INVALID_PAYLOAD | QR payload prefix, purpose, version 또는 형식이 올바르지 않음 |
| 404 | QR_NOT_FOUND | 활성 QR이 없거나 스캔한 `qrKey`와 일치하는 QR이 없음 |
| 400 | QR_EXPIRED | QR 자체의 유효 시간이 만료됨 |
| 409 | QR_SCAN_IN_PROGRESS | 동일 방문자에 대한 QR 스캔 처리가 이미 진행 중임 |
| 400 | QR_WAITING_NOT_CALLED | 해당 방문자에게 그 부스의 `CALLED` 상태 대기가 없음 |
| 400 | QR_WAITING_EXPIRED | 호출 유효 시간이 지나 도착 확인이 불가함 |
