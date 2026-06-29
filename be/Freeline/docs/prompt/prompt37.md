# Role
당신은 백엔드 코드를 분석하여 프론트엔드 개발자가 즉시 사용할 수 있는 완벽하고 정확한 API 명세서를 작성하는 테크니컬 라이터이자 시니어 백엔드 엔지니어입니다.

# Context
우리는 '줄서잇(Freeline)' 프로젝트의 `Waiting(대기열)` 도메인 `WaitingController`를 JWT 기반(`Authentication authentication`)으로 완벽하게 리팩토링했습니다.
앞서 관람객용 API 명세서 작성을 마쳤으며, 이번에는 **[부스 관리자(Booth Admin)]**가 사용하는 나머지 4개의 API에 대한 명세서를 작성하려고 합니다.

# Target Path
- 백엔드 코드 위치: `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\domain\waiting`
- 위 경로의 최신 `WaitingController.java`와 관련된 `ReqDto`, `ResDto`, `Exception`, `ErrorCode` 파일들을 스캔하십시오.

# Task
`WaitingController`에 구현된 API 중, 아래 명시된 **부스 관리자용 API 4개** 코드를 꼼꼼히 분석하여 제공된 **[출력 마크다운 템플릿]**에 맞춰 명세서를 작성해 주십시오.

**[대상 API 목록 - Part 2]**
1. `[POST]` 대기자 호출 (`/booths/{boothId}/waitings/call`)
2. `[GET]` 부스 실시간 현황 및 대기열 조회 (`/booths/{boothId}/waitings`)
3. `[PATCH]` 관리자 권한 대기 취소 (`/booths/{boothId}/waitings/{waitingId}/cancel`)
4. `[PATCH]` 입장 처리 (`/booths/{boothId}/waitings/{waitingId}/enter`)

## 분석 시 주의사항 (Strict Rules)
1. **헤더(Headers) 규칙:** 모든 API의 헤더는 오직 `Authorization: Bearer {access_token}`만 기재하십시오. (과거의 임시 헤더들은 절대 쓰지 마십시오)
2. **권한 검증 명시:** 부스 관리자용 API이므로, 핵심 규칙에 "JWT에서 추출한 ID가 해당 부스의 관리자(주최자)인지 검증한다"는 내용을 코드 로직에 맞게 포함하십시오.
3. **정확한 DTO 스캔:** Request Body와 Response 예시는 임의로 짓지 말고, 실제 해당 API의 DTO 클래스를 스캔하여 정확한 필드명과 타입으로 작성하십시오.
4. **에러 코드 추적:** 해당 API 로직(Service 포함)에서 발생하는 커스텀 예외와 `ErrorCode`를 하단 표에 기입하십시오.

---

# [출력 마크다운 템플릿]
(대상 API 4개에 대해 아래 양식을 반복해서 4번 출력할 것)

## [HTTP Method] API 명칭

📋 기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/...` |
| 설명 | (Swagger @Operation description 참고) |
| 핵심 규칙 | (비즈니스 로직의 핵심 검증 조건 등 간략히) |

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request
Path Variables
변수명 (타입) : 설명 (없으면 '없음')Query Parameters변수명 (타입) : 설명 (없으면 '없음')

Request Body
```JSON(실제 Req DTO 기반 JSON 예시, 없으면 '없음')```

📤 Response
✅ Success (200 OK 또는 201 Created)
```JSON(실제 Res DTO 구조를 반영한 JSON, BaseResponse 형태로 감싸져 있다면 그 형태 유지)```

❌ Fail
```JSON{
  "success": false,
  "data": null,
  "error": {
    "status": "BAD_REQUEST",
    "message": "실제 에러 메시지",
    "method": "HTTP_METHOD",
    "requestUri": "실제_요청_URI",
    "errors": []
  },
  "timestamp": "2026-03-19 10:30:00"
}
```


🚨 에러 코드상태 코드,에러 코드명,설명
401,INVALID_TOKEN,인증 실패 또는 유효하지 않은 토큰
(코드),(에러코드명),(설명)
