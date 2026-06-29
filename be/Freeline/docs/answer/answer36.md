# Waiting 도메인 API 명세서 Part 1

기준 코드:

- `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`
- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/*`
- `src/main/java/com/freeline/domain/waiting/converter/WaitingConverter.java`
- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/main/java/com/freeline/common/error/exception/handler/GlobalExceptionHandler.java`

중요 반영 사항:

- 모든 API는 JWT 인증 기반이며, 문서상의 인증 헤더는 `Authorization: Bearer {access_token}`만 사용한다.
- 이번 문서는 관람객(Visitor)용 API 6개만 포함한다.
- 대상 API는 모두 Request Body가 없다.

---

## [POST] 대기 등록

📋 기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/booths/{boothId}/waitings` |
| 설명 | 관람객이 특정 부스의 대기열에 등록합니다. |
| 핵심 규칙 | 부스가 존재해야 하며, 같은 부스에 이미 활성 대기가 있으면 등록할 수 없다. 관람객의 전체 활성 대기 수는 최대 3개까지 허용된다. |

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request
Path Variables

- `boothId` (Long) : 부스 식별자

Query Parameters

- 없음

Request Body
```json
없음
```

📤 Response
✅ Success (201 Created)
```json
{
  "success": true,
  "data": {
    "waiting_id": 301,
    "waiting_num": 14,
    "current_rank": 14,
    "status": "WAITING",
    "visitor_queue_status": "FREE"
  },
  "error": null,
  "timestamp": "2026-03-19 10:30:00"
}
```

❌ Fail
```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "CONFLICT",
    "message": "이미 해당 부스에 진행 중인 대기가 존재합니다.",
    "method": "POST",
    "requestUri": "/api/v1/booths/12/waitings",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드
상태 코드,에러 코드명,설명
401,INVALID_TOKEN,인증 실패 또는 유효하지 않은 토큰
404,BOOTH_NOT_FOUND,존재하지 않는 부스입니다.
409,ALREADY_WAITING_FOR_BOOTH,이미 해당 부스에 진행 중인 대기가 존재합니다.
403,MAX_WAITING_EXCEEDED,최대 활성 대기 개수(3개)를 초과할 수 없습니다.

💡 참고사항

- Request Body가 없는 API다.
- 응답 DTO `WaitingCreateResDto`는 `snake_case`로 직렬화된다.
- `waiting_num`은 해당 부스에서 발급된 실제 대기 번호이고, `current_rank`는 현재 순번이다.
- `visitor_queue_status`는 `VisitorQueueStatus` Enum 기반으로 아래 값을 가진다.
  - `FREE` : 현재 프런트 큐 점유나 이용 중 상태가 없음
  - `FRONT_QUEUE_OCCUPIED` : 호출 또는 도착확인 완료 상태의 대기가 있음
  - `IN_BOOTH` : 이미 입장(`ENTERED`)한 대기가 있음

---

## [DELETE] 대기 취소

📋 기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/waitings/{waitingId}` |
| 설명 | 관람객이 자신의 대기 내역을 직접 취소합니다. |
| 핵심 규칙 | 대기 소유자가 본인인지 검증한다. 이미 종료, 만료, 취소된 대기는 다시 취소할 수 없다. |

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request
Path Variables

- `waitingId` (Long) : 대기 식별자

Query Parameters

- 없음

Request Body
```json
없음
```

📤 Response
✅ Success (200 OK)
```json
{
  "success": true,
  "data": null,
  "error": null,
  "timestamp": "2026-03-19 10:30:00"
}
```

❌ Fail
```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "FORBIDDEN",
    "message": "본인의 대기 내역만 제어할 수 있습니다.",
    "method": "DELETE",
    "requestUri": "/api/v1/waitings/301",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드
상태 코드,에러 코드명,설명
401,INVALID_TOKEN,인증 실패 또는 유효하지 않은 토큰
404,NOT_FOUND,리소스를 찾을 수 없습니다.
403,WAITING_ACCESS_DENIED,본인의 대기 내역만 제어할 수 있습니다.
400,INVALID_WAITING_STATUS_FOR_CANCEL,이미 종료되거나 취소된 대기는 취소할 수 없습니다.

💡 참고사항

- 성공 시 별도 DTO 없이 `BaseResponse<Void>` 형태로 `data: null`을 반환한다.
- 대기 상태가 `EXITED`, `EXPIRED`, `CANCELED` 중 하나면 취소할 수 없다.
- 대기 엔티티 조회 실패 시 `WaitingException(ErrorCode.NOT_FOUND)`가 발생하므로 에러 코드명은 공통 `NOT_FOUND`다.

---

## [PATCH] 대기 순번 미루기

📋 기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/waitings/{waitingId}/postpone` |
| 설명 | 관람객이 자신의 대기 순번을 한 칸 뒤로 미룹니다. |
| 핵심 규칙 | 본인 대기만 가능하며 상태가 `WAITING`이어야 한다. 미루기 제한 횟수를 초과할 수 없고, 뒤에 교환할 다음 대기자가 있어야 한다. |

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request
Path Variables

- `waitingId` (Long) : 대기 식별자

Query Parameters

- 없음

Request Body
```json
없음
```

📤 Response
✅ Success (200 OK)
```json
{
  "success": true,
  "data": {
    "waiting_id": 301,
    "new_rank": 4,
    "remaining_postpone_count": 1
  },
  "error": null,
  "timestamp": "2026-03-19 10:30:00"
}
```

❌ Fail
```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "BAD_REQUEST",
    "message": "대기열의 마지막 순서이므로 더 이상 미룰 수 없습니다.",
    "method": "PATCH",
    "requestUri": "/api/v1/waitings/301/postpone",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드
상태 코드,에러 코드명,설명
401,INVALID_TOKEN,인증 실패 또는 유효하지 않은 토큰
404,NOT_FOUND,리소스를 찾을 수 없습니다.
403,WAITING_ACCESS_DENIED,본인의 대기 내역만 제어할 수 있습니다.
400,INVALID_WAITING_STATUS_FOR_POSTPONE,대기 중(WAITING) 상태에서만 순번을 미룰 수 있습니다.
403,POSTPONE_LIMIT_EXCEEDED,순번 미루기 허용 횟수를 초과했습니다.
400,CANNOT_POSTPONE_LAST_IN_LINE,대기열의 마지막 순서이므로 더 이상 미룰 수 없습니다.

💡 참고사항

- 응답 DTO `WaitingPostponeResDto`는 `snake_case`로 직렬화된다.
- 서비스는 실제로 현재 대기와 바로 다음 `WAITING` 상태 대기의 `waitingNumber`를 서로 swap 한다.
- `remaining_postpone_count`는 `resolveDeferLimit(boothId) - waiting.getDeferCount()`로 계산된다.
- 기본 미루기 가능 횟수는 정책이 없을 경우 `0`이다.

---

## [PATCH] 이용 종료

📋 기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/waitings/{waitingId}/exit` |
| 설명 | 관람객이 체험을 마치고 퇴장 처리합니다. |
| 핵심 규칙 | 본인 대기만 가능하며, 현재 상태가 `ENTERED`일 때만 종료할 수 있다. |

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request
Path Variables

- `waitingId` (Long) : 대기 식별자

Query Parameters

- 없음

Request Body
```json
없음
```

📤 Response
✅ Success (200 OK)
```json
{
  "success": true,
  "data": {
    "waiting_id": 301,
    "status": "EXITED",
    "exited_at": "2026-03-16T14:30:00"
  },
  "error": null,
  "timestamp": "2026-03-19 10:30:00"
}
```

❌ Fail
```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "BAD_REQUEST",
    "message": "입장(ENTERED) 상태인 경우에만 퇴장 처리할 수 있습니다.",
    "method": "PATCH",
    "requestUri": "/api/v1/waitings/301/exit",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드
상태 코드,에러 코드명,설명
401,INVALID_TOKEN,인증 실패 또는 유효하지 않은 토큰
404,NOT_FOUND,리소스를 찾을 수 없습니다.
403,WAITING_ACCESS_DENIED,본인의 대기 내역만 제어할 수 있습니다.
400,INVALID_WAITING_STATUS_FOR_EXIT,입장(ENTERED) 상태인 경우에만 퇴장 처리할 수 있습니다.

💡 참고사항

- 응답 DTO `WaitingExitResDto`는 `snake_case`로 직렬화된다.
- 성공 시 상태는 `EXITED`로 변경되고 `exited_at`이 현재 시각으로 기록된다.
- TODO 주석상 이후 부스 관리자 화면 갱신용 SSE 연동이 예정되어 있지만, 현재 API 응답에는 포함되지 않는다.

---

## [GET] 내 대기 목록 조회

📋 기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/visitors/me/waitings` |
| 설명 | 관람객의 활성 대기 목록과 현재 대기 상태를 조회합니다. |
| 핵심 규칙 | JWT에서 추출한 관람객 ID 기준으로 활성 대기만 조회한다. 각 대기별 순번과 미루기 가능 여부를 계산해 내려준다. |

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request
Path Variables

- 없음

Query Parameters

- 없음

Request Body
```json
없음
```

📤 Response
✅ Success (200 OK)
```json
{
  "success": true,
  "data": {
    "visitor_queue_status": "FREE",
    "waitings": [
      {
        "waiting_id": 301,
        "booth_name": "SSAFY 굿즈 부스",
        "status": "WAITING",
        "my_rank": 5,
        "postpone_available": false
      }
    ]
  },
  "error": null,
  "timestamp": "2026-03-19 10:30:00"
}
```

❌ Fail
```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "UNAUTHORIZED",
    "message": "유효하지 않은 토큰입니다.",
    "method": "GET",
    "requestUri": "/api/v1/visitors/me/waitings",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드
상태 코드,에러 코드명,설명
401,INVALID_TOKEN,인증 실패 또는 유효하지 않은 토큰

💡 참고사항

- 활성 대기 상태는 `WAITING`, `CALLED`, `REGISTERED`, `ENTERED` 4가지만 포함한다.
- 응답 DTO `VisitorWaitingListResDto`, `VisitorWaitingResDto`는 `snake_case`로 직렬화된다.
- `my_rank`는 `WAITING`, `CALLED`, `REGISTERED` 상태에서만 계산되며, 그 외 상태에서는 `0`이 될 수 있다.
- `postpone_available`은 아래 조건을 모두 만족할 때만 `true`다.
  - 상태가 `WAITING`
  - 현재 `deferCount < resolveDeferLimit(boothId)`
- `visitor_queue_status` 값 설명:
  - `FREE` : 활성 대기만 있을 뿐, 프런트 큐 점유나 이용 중 상태가 아님
  - `FRONT_QUEUE_OCCUPIED` : `CALLED` 또는 `REGISTERED` 상태 대기가 있음
  - `IN_BOOTH` : `ENTERED` 상태 대기가 있음

---

## [GET] 부스 예상 대기 시간 조회

📋 기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/booths/{boothId}/waitings/expected-time` |
| 설명 | 특정 부스의 현재 대기 수와 예상 대기 시간을 조회합니다. |
| 핵심 규칙 | 부스 존재 여부를 확인한 뒤, `WAITING` 상태 대기 수와 부스 정책의 체류 시간으로 예상 분 단위를 계산한다. |

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request
Path Variables

- `boothId` (Long) : 부스 식별자

Query Parameters

- 없음

Request Body
```json
없음
```

📤 Response
✅ Success (200 OK)
```json
{
  "success": true,
  "data": {
    "booth_id": 12,
    "current_rank": 7,
    "estimated_minutes": 70,
    "avg_stay_time": 10
  },
  "error": null,
  "timestamp": "2026-03-19 10:30:00"
}
```

❌ Fail
```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "NOT_FOUND",
    "message": "존재하지 않는 부스입니다.",
    "method": "GET",
    "requestUri": "/api/v1/booths/12/waitings/expected-time",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드
상태 코드,에러 코드명,설명
401,INVALID_TOKEN,인증 실패 또는 유효하지 않은 토큰
404,BOOTH_NOT_FOUND,존재하지 않는 부스입니다.

💡 참고사항

- 응답 DTO `WaitingExpectedTimeResDto`는 `snake_case`로 직렬화된다.
- 컨트롤러는 인증된 사용자 ID를 읽기만 하고 서비스 파라미터로 넘기지 않는다. 즉 인증은 필요하지만, 실제 비즈니스 계산은 `boothId` 기준이다.
- `current_rank`는 `WAITING` 상태 대기 수를 그대로 사용한다.
- 평균 체류 시간(`avg_stay_time`)과 예상 대기 시간(`estimated_minutes`) 계산 방식:
  - 부스 정책 `stayTime`이 0 이하이거나 없으면 둘 다 `0`
  - `avg_stay_time = ceil(stayTimeSeconds / 60)`
  - `estimated_minutes = ceil(currentRank * stayTimeSeconds / 60)`

---

## 공통 특이사항

1. 이 문서의 6개 API는 모두 Request Body가 없다.
2. 성공 응답은 모두 `BaseResponse`로 감싸진다.
3. 실패 응답은 `GlobalExceptionHandler` 기준으로 `BaseResponse.fail(ErrorResponse)` 구조를 사용하므로 `data: null`이 포함된다.
4. `Waiting` 관련 응답 DTO는 대부분 `snake_case` 직렬화를 사용한다.
5. 대기 엔티티 조회 실패 시 관람객 API에서도 `WaitingException(ErrorCode.NOT_FOUND)`가 사용되므로, 에러 코드명이 도메인 전용이 아니라 공통 `NOT_FOUND`인 점에 주의해야 한다.
