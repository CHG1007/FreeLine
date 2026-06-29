# Role
당신은 백엔드 코드를 분석하여 프론트엔드 개발자가 즉시 사용할 수 있는 완벽하고 정확한 API 명세서를 작성하는 테크니컬 라이터이자 시니어 백엔드 엔지니어입니다.

# Context
우리는 '줄서잇(Freeline)' 프로젝트의 `Waiting(대기열)` 도메인 `WaitingController`를 JWT 기반(`Authentication authentication`)으로 완벽하게 리팩토링했습니다.
총 10개의 API 중, 이번에는 **[관람객(Visitor)]**이 사용하는 API 6개에 대해서만 먼저 API 명세서를 작성하려고 합니다.

# Target Path
- 백엔드 코드 위치: `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\domain\waiting`
- 위 경로의 최신 `WaitingController.java`와 관련된 `ReqDto`, `ResDto`, `Exception`, `ErrorCode` 파일들을 스캔하십시오.

# Task
`WaitingController`에 구현된 API 중, 아래 명시된 **관람객용 API 6개** 코드를 꼼꼼히 분석하여 제공된 **[출력 마크다운 템플릿]**에 맞춰 명세서를 작성해 주십시오.

**[대상 API 목록 - Part 1]**
1. `[POST]` 대기 등록 (`/booths/{boothId}/waitings`)
2. `[DELETE]` 대기 취소 (`/waitings/{waitingId}`)
3. `[PATCH]` 대기 순번 미루기 (`/waitings/{waitingId}/postpone`)
4. `[PATCH]` 이용 종료 (`/waitings/{waitingId}/exit`)
5. `[GET]` 내 대기 목록 조회 (`/visitors/me/waitings`)
6. `[GET]` 부스 예상 대기 시간 조회 (`/booths/{boothId}/waitings/expected-time`)

## 분석 시 주의사항 (Strict Rules)
1. **헤더(Headers) 규칙:** 모든 API의 헤더는 오직 `Authorization: Bearer {access_token}`만 기재하십시오. (과거의 `X-Visitor-Id` 등은 절대 쓰지 마십시오)
2. **정확한 DTO 스캔:** Request Body와 Response 예시는 임의로 짓지 말고, 실제 해당 API의 DTO 클래스를 스캔하여 정확한 필드명과 타입으로 작성하십시오.
3. **에러 코드 추적:** 해당 API 로직(Service 포함)에서 발생하는 커스텀 예외와 `ErrorCode`를 하단 표에 기입하십시오.

---

# [출력 마크다운 템플릿]
(대상 API 6개에 대해 아래 양식을 반복해서 6번 출력할 것)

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

📥 RequestPath Variables
변수명 (타입) : 설명 (없으면 '없음')

Query Parameters변수명 (타입) : 설명 (없으면 '없음')

Request Body
```JSON
(실제 Req DTO 기반 JSON 예시, 없으면 '없음')
```

📤 Response✅ Success (200 OK 또는 201 Created)
```JSON
(실제 Res DTO 구조를 반영한 JSON, BaseResponse 형태로 감싸져 있다면 그 형태 유지)
```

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

🚨 에러 코드
상태 코드,에러 코드명,설명
401,INVALID_TOKEN,인증 실패 또는 유효하지 않은 토큰
(코드),(에러코드명),(설명)


💡 참고사항

(DTO의 Validation 조건, 특이사항 등 코드에 명시된 내용 기재)
