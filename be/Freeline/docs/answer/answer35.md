# Event 도메인 API 명세서

기준 코드:

- `src/main/java/com/freeline/domain/event/controller/EventController.java`
- `src/main/java/com/freeline/domain/event/service/EventService.java`
- `src/main/java/com/freeline/domain/event/dto/request/*`
- `src/main/java/com/freeline/domain/event/dto/response/*`
- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/main/java/com/freeline/common/error/exception/handler/GlobalExceptionHandler.java`

중요 반영 사항:

- 최신 `EventController`는 임시 관리자 식별 헤더를 사용하지 않는다.
- 모든 API는 Spring Security JWT 인증을 거친 뒤 `Authentication authentication`에서 사용자 ID를 추출한다.
- 따라서 문서의 인증 헤더는 `Authorization: Bearer {access_token}`만 기재한다.

---

## [POST] 행사 생성

📋 기본 정보

항목 | 내용
---|---
Endpoint | `/api/v1/events`
설명 | 주최자가 신규 행사를 생성합니다.
핵심 규칙 | 생성 시 상태는 항상 `DRAFT`로 저장된다. 종료일이 시작일보다 빠르면 생성할 수 없다.

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request

Path Variables

없음

Query Parameters

없음

Request Body

```json
{
  "name": "2026 SSAFY 도서 축제",
  "description": "다양한 IT 서적과 세미나를 즐길 수 있는 행사입니다.",
  "startDate": "2026-04-01",
  "endDate": "2026-04-03",
  "openTime": "10:00:00",
  "closeTime": "18:00:00",
  "locationAddress": "서울특별시 강남구 테헤란로 123",
  "thumbnailImageUrl": "https://example.com/images/event-thumbnail.png"
}
```

📤 Response

✅ Success (201 Created)

```json
{
  "success": true,
  "data": {
    "eventId": 1,
    "status": "DRAFT",
    "createdAt": "2026-03-19 10:30:00"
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
    "message": "행사 종료일이 시작일보다 빠를 수 없습니다.",
    "method": "POST",
    "requestUri": "/api/v1/events",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드

상태 코드 | 에러 코드명 | 설명
---|---|---
401 | INVALID_TOKEN | 인증 실패 또는 유효하지 않은 토큰
400 | INVALID_INPUT | 필수값 누락, JSON 타입 오류, Bean Validation 실패
400 | INVALID_EVENT_PERIOD | 행사 종료일이 시작일보다 빠를 수 없습니다.

💡 참고사항

- `name`, `description`, `startDate`, `endDate`, `openTime`, `closeTime`, `locationAddress`는 필수다.
- `thumbnailImageUrl`은 선택값이다.
- `Authentication.getName()`에서 추출한 JWT subject가 내부적으로 행사 관리자 ID로 사용된다.
- 생성 시 상태를 요청으로 받지 않으며, 항상 `DRAFT`로 저장된다.
- 운영 시작/종료 시간의 선후관계는 현재 별도 검증하지 않는다.

---

## [GET] 전체 행사 목록 조회

📋 기본 정보

항목 | 내용
---|---
Endpoint | `/api/v1/events`
설명 | 최신 생성일 기준으로 전체 행사 목록을 조회합니다.
핵심 규칙 | `status=ALL`이면 전체 조회, 그 외에는 상태 필터 조회다. 현재 코드상 JWT 인증은 사용하지만 목록 조회에 관리자별 권한 필터는 적용되지 않는다.

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request

Path Variables

없음

Query Parameters

- `status` (String) : 행사 상태 필터, 기본값 `ALL`
- `page` (Integer) : 페이지 번호, 기본값 `0`
- `size` (Integer) : 페이지 크기, 기본값 `10`

Request Body

없음

📤 Response

✅ Success (200 OK)

```json
{
  "content": [
    {
      "eventId": 1,
      "name": "2026 SSAFY 도서 축제",
      "startDate": "2026-04-01",
      "endDate": "2026-04-03",
      "status": "DRAFT",
      "thumbnailImageUrl": "https://example.com/images/event-thumbnail.png",
      "createdAt": "2026-03-19 10:30:00"
    }
  ],
  "hasNext": false,
  "totalPages": 1,
  "totalElements": 1,
  "page": 0,
  "size": 10,
  "isFirst": true,
  "isLast": true
}
```

❌ Fail

```json
{
  "success": false,
  "data": null,
  "error": {
    "status": "BAD_REQUEST",
    "message": "유효하지 않은 입력값입니다.",
    "method": "GET",
    "requestUri": "/api/v1/events",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드

상태 코드 | 에러 코드명 | 설명
---|---|---
401 | INVALID_TOKEN | 인증 실패 또는 유효하지 않은 토큰
400 | INVALID_INPUT | `status`가 허용된 상태값이 아니거나 타입이 올바르지 않음

💡 참고사항

- 이 API만 `BaseResponse`가 아니라 `PageResponse`를 직접 반환한다.
- 허용 상태값: `ALL`, `DRAFT`, `READY`, `OPEN`, `CLOSED`, `CANCELED`
- 상태값은 내부에서 `status.toUpperCase()`로 파싱하므로 소문자 입력도 허용된다.
- 현재 서비스 구현은 JWT에서 관리자 ID를 추출하지만, 실제 조회 쿼리에는 반영하지 않는다.
  즉 전체 행사 또는 상태별 전체 행사를 반환하는 구조다.

---

## [GET] 행사 상세 조회

📋 기본 정보

항목 | 내용
---|---
Endpoint | `/api/v1/events/{eventId}`
설명 | 주최자가 본인이 관리하는 행사 상세 정보를 조회합니다.
핵심 규칙 | 행사 존재 여부와 소유권을 검증한다. `includeBooths=true`여도 현재 구현은 실제 부스를 조회하지 않고 빈 배열만 반환한다.

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request

Path Variables

- `eventId` (Long) : 행사 식별자

Query Parameters

- `includeBooths` (Boolean) : 부스 요약 포함 여부, 기본값 `false`

Request Body

없음

📤 Response

✅ Success (200 OK)

```json
{
  "success": true,
  "data": {
    "eventId": 102,
    "eventAdminId": 5,
    "name": "2026 SSAFY 도서 축제",
    "description": "IT 서적과 굿즈를 만날 수 있는 특별한 전시회입니다.",
    "authCode": null,
    "startDate": "2026-04-01",
    "endDate": "2026-04-03",
    "openTime": "09:00:00",
    "closeTime": "18:00:00",
    "locationAddress": "서울특별시 강남구 테헤란로 212",
    "thumbnailImageUrl": "https://cdn.freeline.com/thumb.jpg",
    "mapImageUrl": null,
    "status": "OPEN",
    "createdAt": "2026-03-01 10:00:00",
    "updatedAt": "2026-03-09 08:54:00",
    "booths": null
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
    "status": "FORBIDDEN",
    "message": "요청한 리소스에 접근할 권한이 없습니다.",
    "method": "GET",
    "requestUri": "/api/v1/events/102",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드

상태 코드 | 에러 코드명 | 설명
---|---|---
401 | INVALID_TOKEN | 인증 실패 또는 유효하지 않은 토큰
404 | EVENT_NOT_FOUND | 존재하지 않는 행사입니다.
403 | ACCESS_DENIED | JWT에서 추출한 사용자 ID가 해당 행사 주최자와 다름

💡 참고사항

- `includeBooths=false`면 `booths`는 `null`이다.
- `includeBooths=true`면 현재는 실제 부스 조회 없이 `[]`만 반환한다.
- `authCode`는 현재 항상 `null`이다.
- `mapImageUrl` 필드는 DTO에 존재하지만 `EventConverter`에서 현재 항상 `null`을 넣는다.

---

## [GET] 행사 운영 대시보드 조회

📋 기본 정보

항목 | 내용
---|---
Endpoint | `/api/v1/events/{eventId}/dashboard`
설명 | 실시간 행사 운영 현황 대시보드를 조회합니다.
핵심 규칙 | 행사 존재 여부와 소유권을 검증하고, 상태가 `OPEN`인 행사만 조회할 수 있다. 현재 응답 데이터는 실제 집계가 아니라 서비스 내부 고정값이다.

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request

Path Variables

- `eventId` (Long) : 행사 식별자

Query Parameters

없음

Request Body

없음

📤 Response

✅ Success (200 OK)

```json
{
  "success": true,
  "data": {
    "event_id": 102,
    "event_status": "OPEN",
    "summary": {
      "total_waiting_teams": 156,
      "total_completed_teams": 430,
      "average_waiting_time": 45,
      "active_booths_count": 12
    },
    "booth_congestion": {
      "smooth": 8,
      "normal": 3,
      "congested": 1
    },
    "top_waiting_booths": [
      {
        "booth_id": 15,
        "name": "인기 굿즈존",
        "waiting_teams": 45,
        "expected_wait_min": 90
      }
    ],
    "last_updated": "2026-03-19T10:30:00"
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
    "message": "진행 중(OPEN)인 행사만 대시보드를 조회할 수 있습니다.",
    "method": "GET",
    "requestUri": "/api/v1/events/102/dashboard",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드

상태 코드 | 에러 코드명 | 설명
---|---|---
401 | INVALID_TOKEN | 인증 실패 또는 유효하지 않은 토큰
404 | EVENT_NOT_FOUND | 존재하지 않는 행사입니다.
403 | ACCESS_DENIED | JWT에서 추출한 사용자 ID가 해당 행사 주최자와 다름
400 | EVENT_NOT_OPEN_FOR_DASHBOARD | 진행 중(`OPEN`)인 행사만 대시보드를 조회할 수 있습니다.

💡 참고사항

- `EventDashboardResDto`, `DashboardSummaryDto`, `BoothCongestionDto`, `TopWaitingBoothDto`는 `snake_case`로 직렬화된다.
- 현재 서비스는 실제 DB 통계가 아니라 하드코딩된 샘플 값을 반환한다.
- 현재 기준 상위 대기 부스는 1건이며 `"인기 굿즈존"`으로 고정돼 있다.

---

## [PATCH] 행사 수정

📋 기본 정보

항목 | 내용
---|---
Endpoint | `/api/v1/events/{eventId}`
설명 | 행사 정보와 상태를 부분 수정합니다.
핵심 규칙 | 부분 수정 API다. `status=OPEN`으로 변경하려면 지도 이미지가 선행 등록되어 있어야 한다. `validateOnly=true`면 검증만 수행하고 저장하지 않는다.

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request

Path Variables

- `eventId` (Long) : 행사 식별자

Query Parameters

- `validateOnly` (Boolean) : 검증 전용 여부, 기본값 `false`

Request Body

```json
{
  "name": "2026 SSAFY Book Fair",
  "status": "OPEN",
  "startDate": "2026-04-01",
  "endDate": "2026-04-03",
  "openTime": "10:00:00",
  "closeTime": "18:00:00",
  "locationAddress": "Seoul Gangnam-gu Teheran-ro 123",
  "thumbnailImageUrl": "https://example.com/images/event-thumbnail.png"
}
```

📤 Response

✅ Success (200 OK)

```json
{
  "success": true,
  "data": {
    "eventId": 201,
    "status": "OPEN",
    "updatedAt": "2026-03-19 10:30:00"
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
    "message": "지도 이미지 등록 전에는 OPEN 상태로 변경할 수 없습니다.",
    "method": "PATCH",
    "requestUri": "/api/v1/events/201",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드

상태 코드 | 에러 코드명 | 설명
---|---|---
401 | INVALID_TOKEN | 인증 실패 또는 유효하지 않은 토큰
404 | EVENT_NOT_FOUND | 존재하지 않는 행사입니다.
403 | ACCESS_DENIED | JWT에서 추출한 사용자 ID가 해당 행사 주최자와 다름
400 | INVALID_INPUT | `status` 파싱 실패, JSON 타입 오류 등
400 | INVALID_EVENT_PERIOD | 수정 결과 종료일이 시작일보다 빠를 수 없습니다.
400 | MAP_IMAGE_REQUIRED_FOR_OPEN | `OPEN` 상태로 변경하려면 지도 이미지가 등록되어 있어야 합니다.

💡 참고사항

- `EventUpdateReqDto`의 모든 필드는 선택값이다.
- `description` 필드가 없으므로 행사 설명은 이 API로 수정할 수 없다.
- `validateOnly=true`면 DB 저장 없이 검증만 하고 현재 `updatedAt`을 반환한다.
- 상태값 허용 범위: `DRAFT`, `READY`, `OPEN`, `CLOSED`, `CANCELED`

상태 설명:

- `DRAFT` : 초안 상태
- `READY` : 공개 준비 상태
- `OPEN` : 운영 중 상태
- `CLOSED` : 종료 상태
- `CANCELED` : 취소 상태

---

## [PUT] 행사 운영 정책 설정 및 수정

📋 기본 정보

항목 | 내용
---|---
Endpoint | `/api/v1/events/{eventId}/policies`
설명 | 행사의 대기열 운영 기본 정책을 생성하거나 수정합니다.
핵심 규칙 | 이미 정책이 있으면 수정, 없으면 생성하는 upsert 방식이다. 행사 소유권을 검증한다.

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request

Path Variables

- `eventId` (Long) : 행사 식별자

Query Parameters

없음

Request Body

```json
{
  "default_stay_sec": 300,
  "default_max_waiting": 100,
  "default_call_count": 5,
  "default_call_ttl": 60,
  "default_defer_limit": 2
}
```

📤 Response

✅ Success (200 OK)

```json
{
  "success": true,
  "data": {
    "policy_id": 1,
    "event_id": 10,
    "updated_at": "2026-03-19 10:30:00"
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
    "message": "유효하지 않은 입력값입니다.",
    "method": "PUT",
    "requestUri": "/api/v1/events/10/policies",
    "errors": [
      {
        "field": "defaultStaySec",
        "message": "예상 체류 시간은 0보다 커야 합니다."
      }
    ]
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드

상태 코드 | 에러 코드명 | 설명
---|---|---
401 | INVALID_TOKEN | 인증 실패 또는 유효하지 않은 토큰
404 | EVENT_NOT_FOUND | 존재하지 않는 행사입니다.
403 | ACCESS_DENIED | JWT에서 추출한 사용자 ID가 해당 행사 주최자와 다름
400 | INVALID_INPUT | Bean Validation 실패 또는 JSON 타입 오류

💡 참고사항

- 요청과 응답 모두 `snake_case` 직렬화다.
- 필드 검증 규칙:
  - `default_stay_sec` : 필수, 0보다 커야 함
  - `default_max_waiting` : 필수, 0 이상
  - `default_call_count` : 필수, 0 이상
  - `default_call_ttl` : 필수, 0 이상
  - `default_defer_limit` : 필수, 0 이상
- 정책 생성과 수정은 동일 엔드포인트와 동일 응답 구조를 사용한다.

---

## [DELETE] 행사 삭제

📋 기본 정보

항목 | 내용
---|---
Endpoint | `/api/v1/events/{eventId}`
설명 | 행사를 삭제합니다.
핵심 규칙 | 행사 존재 여부와 소유권을 검증한다. 상태가 `OPEN`이면 삭제할 수 없다.

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request

Path Variables

- `eventId` (Long) : 행사 식별자

Query Parameters

- `cascade` (Boolean) : 연쇄 삭제 여부, 기본값 `false`

Request Body

없음

📤 Response

✅ Success (200 OK)

```json
{
  "success": true,
  "data": {
    "eventId": 1,
    "deletedAt": "2026-03-19 10:30:00"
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
    "message": "진행 중(OPEN)인 행사는 바로 삭제할 수 없습니다. 종료 처리 후 삭제해 주세요.",
    "method": "DELETE",
    "requestUri": "/api/v1/events/1",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```

🚨 에러 코드

상태 코드 | 에러 코드명 | 설명
---|---|---
401 | INVALID_TOKEN | 인증 실패 또는 유효하지 않은 토큰
404 | EVENT_NOT_FOUND | 존재하지 않는 행사입니다.
403 | ACCESS_DENIED | JWT에서 추출한 사용자 ID가 해당 행사 주최자와 다름
409 | CANNOT_DELETE_OPEN_EVENT | 진행 중(`OPEN`)인 행사는 바로 삭제할 수 없습니다.

💡 참고사항

- `cascade` 파라미터는 현재 비즈니스 분기에는 사용되지 않고 로그에만 남는다.
- 성공 시 `204 No Content`가 아니라 `200 OK`와 삭제 결과 DTO를 반환한다.

---

## 공통 특이사항 정리

1. 모든 Event API는 JWT 인증이 필요하며, 컨트롤러는 `Authentication authentication`에서 `authentication.getName()`을 꺼내 내부적으로 관리자 ID로 사용한다.
2. 문서상 임시 관리자 식별 헤더는 존재하지 않는다.
3. 실패 응답의 실제 구조는 `BaseResponse.fail(ErrorResponse)` 기준이므로 `data: null`이 포함된다.
4. `GET /api/v1/events`는 인증은 필요하지만 현재 서비스 로직에서 관리자별 목록 분리가 적용되지 않는다.
5. `GET /api/v1/events/{eventId}`의 `mapImageUrl`은 DTO 필드가 있어도 현재 구현상 항상 `null`이다.
6. `GET /api/v1/events/{eventId}/dashboard`는 현재 실제 집계가 아니라 하드코딩된 예시 데이터를 반환한다.
