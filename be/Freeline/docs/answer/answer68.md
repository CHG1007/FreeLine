# 부스 관리자 목록 조회 API 명세

## 1. 기본 정보

| 항목 | 값 |
| --- | --- |
| HTTP Method | `GET` |
| Endpoint | `/api/v1/auth/booth-admins/events/{eventId}` |
| Authorization | `Bearer {System_Admin_Token}` |
| API Summary | 해당 행사에 속한 모든 부스 관리자 계정 목록과 매핑된 부스 정보를 조회합니다. |

## 2. Request 파라미터

### Path Variable

| 파라미터명 | 타입 | 필수 여부 | 설명 |
| --- | --- | --- | --- |
| `eventId` | `Long` | 필수 | 조회 대상 행사 ID |

### Request 예시

```http
GET /api/v1/auth/booth-admins/events/1 HTTP/1.1
Host: localhost:8080
Authorization: Bearer {System_Admin_Token}
```

## 3. Response 구조

### 최상위 응답 구조

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| `success` | `boolean` | 요청 성공 여부 |
| `message` | `String` | 응답 메시지 |
| `data` | `BoothAdminListResDto[]` | 부스 관리자 목록 데이터 |
| `error` | `Object \| null` | 오류 정보, 성공 시 `null` |
| `timestamp` | `String` | 응답 시각 (`yyyy-MM-dd HH:mm:ss`) |

### `data[]` 필드 설명

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| `adminId` | `Long` | 부스 관리자 PK |
| `boothId` | `Long` | 매핑된 부스 PK |
| `boothName` | `String` | 매핑된 부스명 |
| `loginId` | `String` | 부스 관리자 로그인 ID |
| `name` | `String` | 부스 관리자 이름 |
| `email` | `String` | 부스 관리자 이메일 |
| `company` | `String` | 부스 관리자 소속 회사명 |
| `status` | `String` | 계정 상태 (`CREATED`, `MAILED`, `LOGGED_IN`, `COMPLETED`) |
| `lastLoginAt` | `LocalDateTime` | 마지막 로그인 시각 |

## 4. 성공 응답 예시

### 200 OK

```json
{
  "success": true,
  "message": "성공적으로 처리했습니다.",
  "data": [
    {
      "adminId": 101,
      "boothId": 11,
      "boothName": "삼성전자",
      "loginId": "evt1_bth11",
      "name": "김담당",
      "email": "booth11@company.com",
      "company": "삼성전자",
      "status": "MAILED",
      "lastLoginAt": "2026-03-25T13:20:45"
    },
    {
      "adminId": 102,
      "boothId": 12,
      "boothName": "LG CNS",
      "loginId": "evt1_bth12",
      "name": "이관리",
      "email": "booth12@company.com",
      "company": "LG CNS",
      "status": "LOGGED_IN",
      "lastLoginAt": "2026-03-25T14:05:10"
    },
    {
      "adminId": 103,
      "boothId": 13,
      "boothName": "현대오토에버",
      "loginId": "evt1_bth13",
      "name": "박운영",
      "email": "booth13@company.com",
      "company": "현대오토에버",
      "status": "CREATED",
      "lastLoginAt": null
    }
  ],
  "error": null,
  "timestamp": "2026-03-25 15:00:00"
}
```
