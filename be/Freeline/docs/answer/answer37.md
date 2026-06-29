# WaitingController 부스 관리자 API 명세서

아래 명세는 최신 [`WaitingController.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/waiting/controller/WaitingController.java) 구현을 기준으로 작성했다.  
주의할 점은 프롬프트에 적힌 `/booths/{boothId}/...` 형태는 현재 코드와 다르며, 실제 구현은 JWT `Authentication`에서 `authentication.getName()`을 꺼내 `Long boothId`로 해석한 뒤 `/booths/me/...` 또는 `waitingId` 기반 엔드포인트로 처리한다는 점이다.

## [PATCH] 대기자 호출

기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/booths/me/waitings/call` |
| 설명 | 현재 부스에서 다음 호출 가능한 대기자를 호출한다. |
| 접근 규칙 | JWT에서 추출한 ID를 부스 ID로 사용한다. 해당 ID로 부스를 조회할 수 있어야 하며, 그 부스의 대기열에서 호출 가능한 첫 번째 대기자를 찾아 호출 처리한다. |

Headers
```json
{
  "Authorization": "Bearer {access_token}"
}
```

Request

Path Variables  
없음

Query Parameters  
없음

Request Body
```json
없음
```

Response

Success (200 OK)
```json
{
  "success": true,
  "data": {
    "waiting_id": 101,
    "waiting_num": 12,
    "status": "CALLED",
    "called_at": "2026-03-19T10:30:00",
    "expires_at": "2026-03-19T10:33:00"
  },
  "error": null,
  "timestamp": "2026-03-19 10:30:00"
}
```

응답 필드 설명

| 필드명 | 타입 | 설명 |
|---|---|---|
| waiting_id | Long | 호출된 대기 ID |
| waiting_num | Integer | 호출된 대기 번호 |
| status | String | 호출 후 상태. 항상 `CALLED` |
| called_at | LocalDateTime | 호출 시각 |
| expires_at | LocalDateTime | 호출 유효 종료 시각 |

동작 세부 규칙

- 서비스는 상태가 `WAITING`인 대기 중 대기번호가 가장 빠른 건부터 조회한다.
- 단, 다른 부스에서 이미 활성 대기(`CALLED`, `REGISTERED`, `ENTERED`)가 존재하는 방문자는 호출 대상에서 제외한다.
- 호출 유효 시간은 부스 정책 `callValidTime`을 사용하며, 값이 없거나 0 이하이면 기본 180초를 사용한다.
- 응답 DTO는 [`WaitingCallResDto.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/waiting/dto/response/WaitingCallResDto.java) 기준이며 `snake_case`로 직렬화된다.

Fail
```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "NOT_FOUND",
    "message": "호출 가능한 대기자가 없습니다.",
    "method": "PATCH",
    "requestUri": "/api/v1/booths/me/waitings/call",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

주요 에러 코드

| 상태 코드 | 에러 코드명 | 설명 |
|---|---|---|
| 401 | INVALID_TOKEN | 인증 실패 또는 유효하지 않은 토큰 |
| 404 | BOOTH_NOT_FOUND | JWT에서 추출한 부스 ID에 해당하는 부스가 존재하지 않음 |
| 404 | CALL_CANDIDATE_NOT_FOUND | 호출 가능한 대기자가 없음 |

## [GET] 부스 실시간 현황 및 대기열 조회

기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/booths/me/queue` |
| 설명 | 현재 부스의 활성 대기열 현황과 대기자 목록을 조회한다. |
| 접근 규칙 | JWT에서 추출한 ID를 부스 ID로 사용한다. 해당 ID로 부스를 조회할 수 있어야 하며, 그 부스의 활성 대기 상태 목록만 반환한다. |

Headers
```json
{
  "Authorization": "Bearer {access_token}"
}
```

Request

Path Variables  
없음

Query Parameters  
없음

Request Body
```json
없음
```

Response

Success (200 OK)
```json
{
  "success": true,
  "data": {
    "booth_id": 7,
    "total_waiting_count": 3,
    "queue_list": [
      {
        "waiting_id": 101,
        "waiting_number": 12,
        "visitor_name": "김프리",
        "status": "WAITING",
        "defer_count": 0,
        "called_at": null
      },
      {
        "waiting_id": 102,
        "waiting_number": 13,
        "visitor_name": "이프리",
        "status": "CALLED",
        "defer_count": 1,
        "called_at": "2026-03-19T10:25:00"
      }
    ]
  },
  "error": null,
  "timestamp": "2026-03-19 10:30:00"
}
```

응답 필드 설명

| 필드명 | 타입 | 설명 |
|---|---|---|
| booth_id | Long | 현재 부스 ID |
| total_waiting_count | Integer | 활성 대기 건수 |
| queue_list | List | 활성 대기 목록 |
| queue_list[].waiting_id | Long | 대기 ID |
| queue_list[].waiting_number | Integer | 대기 번호 |
| queue_list[].visitor_name | String | 방문자 이름 |
| queue_list[].status | String | 대기 상태 |
| queue_list[].defer_count | Integer | 미루기 횟수 |
| queue_list[].called_at | LocalDateTime | 호출 시각. 호출 전이면 `null` |

동작 세부 규칙

- 조회 대상 상태는 `WAITING`, `CALLED`, `REGISTERED`, `ENTERED` 네 가지다.
- 정렬은 대기번호 오름차순이다.
- 응답 DTO는 [`WaitingDashboardResDto.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/waiting/dto/response/WaitingDashboardResDto.java), [`WaitingQueueItemDto.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/waiting/dto/response/WaitingQueueItemDto.java) 기준이며 `snake_case`로 직렬화된다.

Fail
```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "NOT_FOUND",
    "message": "존재하지 않는 부스입니다.",
    "method": "GET",
    "requestUri": "/api/v1/booths/me/queue",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

주요 에러 코드

| 상태 코드 | 에러 코드명 | 설명 |
|---|---|---|
| 401 | INVALID_TOKEN | 인증 실패 또는 유효하지 않은 토큰 |
| 404 | BOOTH_NOT_FOUND | JWT에서 추출한 부스 ID에 해당하는 부스가 존재하지 않음 |

## [DELETE] 관리자 권한 대기 취소

기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/waitings/{waitingId}/admin` |
| 설명 | 부스 관리자가 자신의 부스 대기를 관리자 권한으로 취소한다. |
| 접근 규칙 | JWT에서 추출한 ID를 부스 ID로 사용한다. 먼저 대기 ID로 대기를 조회한 뒤, 해당 대기의 `booth.id`와 JWT에서 추출한 부스 ID가 일치하는지 검증한다. 일치하지 않으면 접근이 거부된다. |

Headers
```json
{
  "Authorization": "Bearer {access_token}"
}
```

Request

Path Variables  
`waitingId` (Long) : 취소할 대기 ID

Query Parameters  
없음

Request Body
```json
없음
```

Response

Success (200 OK)
```json
{
  "success": true,
  "data": null,
  "error": null,
  "timestamp": "2026-03-19 10:30:00"
}
```

동작 세부 규칙

- 취소 가능 여부 검사는 [`WaitingService.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/waiting/service/WaitingService.java) 의 `ADMIN_CANCEL_BLOCKED_STATUSES` 기준으로 수행된다.
- `ENTERED`, `EXITED`, `CANCELED` 상태인 대기는 관리자 취소가 불가능하다.
- 취소 성공 시 상태를 `CANCELED`로 변경하고 `exitedAt`을 현재 시각으로 기록한다.
- 성공 응답은 DTO 없이 `BaseResponse<Void>` 형태로 내려간다.

Fail
```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "FORBIDDEN",
    "message": "요청한 리소스에 접근할 권한이 없습니다.",
    "method": "DELETE",
    "requestUri": "/api/v1/waitings/101/admin",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

주요 에러 코드

| 상태 코드 | 에러 코드명 | 설명 |
|---|---|---|
| 401 | INVALID_TOKEN | 인증 실패 또는 유효하지 않은 토큰 |
| 403 | ACCESS_DENIED | JWT에서 추출한 부스 ID와 대기의 소속 부스 ID가 다름 |
| 404 | NOT_FOUND | `waitingId`에 해당하는 대기가 존재하지 않음 |
| 400 | INVALID_WAITING_STATUS_FOR_CANCEL | 이미 종료되었거나 취소된 상태라 관리자 취소 불가 |

## [PATCH] 입장 처리

기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/waitings/{waitingId}/admit` |
| 설명 | 부스 관리자가 도착 확인 완료된 대기를 입장 처리한다. |
| 접근 규칙 | JWT에서 추출한 ID를 부스 ID로 사용한다. 먼저 대기 ID로 대기를 조회한 뒤, 해당 대기의 `booth.id`와 JWT에서 추출한 부스 ID가 일치하는지 검증한다. 일치하지 않으면 접근이 거부된다. |

Headers
```json
{
  "Authorization": "Bearer {access_token}"
}
```

Request

Path Variables  
`waitingId` (Long) : 입장 처리할 대기 ID

Query Parameters  
없음

Request Body
```json
없음
```

Response

Success (200 OK)
```json
{
  "success": true,
  "data": {
    "waiting_id": 101,
    "status": "ENTERED",
    "entered_at": "2026-03-19T10:30:00"
  },
  "error": null,
  "timestamp": "2026-03-19 10:30:00"
}
```

응답 필드 설명

| 필드명 | 타입 | 설명 |
|---|---|---|
| waiting_id | Long | 입장 처리된 대기 ID |
| status | String | 입장 처리 후 상태. 항상 `ENTERED` |
| entered_at | LocalDateTime | 입장 처리 시각 |

동작 세부 규칙

- 입장 처리는 상태가 `REGISTERED`인 대기에만 허용된다.
- 처리 성공 시 상태를 `ENTERED`로 변경하고 `enteredAt`을 현재 시각으로 기록한다.
- 응답 DTO는 [`WaitingAdmitResDto.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/main/java/com/freeline/domain/waiting/dto/response/WaitingAdmitResDto.java) 기준이며 `snake_case`로 직렬화된다.

Fail
```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "BAD_REQUEST",
    "message": "도착 확인(REGISTERED)이 완료된 대기만 입장 처리할 수 있습니다.",
    "method": "PATCH",
    "requestUri": "/api/v1/waitings/101/admit",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

주요 에러 코드

| 상태 코드 | 에러 코드명 | 설명 |
|---|---|---|
| 401 | INVALID_TOKEN | 인증 실패 또는 유효하지 않은 토큰 |
| 403 | ACCESS_DENIED | JWT에서 추출한 부스 ID와 대기의 소속 부스 ID가 다름 |
| 404 | NOT_FOUND | `waitingId`에 해당하는 대기가 존재하지 않음 |
| 400 | INVALID_STATUS_FOR_ADMIT | `REGISTERED` 상태가 아닌 대기에 대해 입장 처리 시도 |
