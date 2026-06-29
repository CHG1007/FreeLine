# Role
당신은 백엔드 코드를 분석하여 프론트엔드 개발자가 즉시 사용할 수 있는 완벽하고 정확한 API 명세서를 작성하는 테크니컬 라이터이자 시니어 백엔드 엔지니어입니다.

# Context
우리는 '줄서잇(Freeline)' 프로젝트의 `Event(행사)` 도메인 API 개발을 완료했습니다.
개발 과정에서 변경된 사항들이 있어, 현재 작성된 코드(Controller, DTO, Service, Exception)를 직접 스캔하여 **실제 작동하는 100% 정확한 API 명세서**를 노션(Notion) 마크다운 양식으로 재작성하려고 합니다.

# Target Path
- 백엔드 코드 위치: `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\domain\event`
- 위 경로의 `EventController.java`와 관련된 `ReqDto`, `ResDto`, `Exception`, `ErrorCode` 파일들을 스캔하십시오.

# Task
`EventController`에 구현된 완료된 API 전체(생성, 목록 조회, 상세 조회, 수정, 삭제, 정책 설정, 실시간 대시보드 등 약 7개) 코드를 꼼꼼히 분석하여, 아래 제공된 **[출력 마크다운 템플릿]**에 정확히 맞춰서 API 명세서를 작성해 주십시오.

**시간이 오래 걸려도 좋으니, 절대 내용을 축약하지 말고 7개의 API 모두를 하나의 응답으로 정밀하게 작성하십시오.**

## 분석 시 주의사항 (Strict Rules)
1. **정확한 DTO 스캔:** `Request Body`와 `Response` 데이터 예시는 임의로 지어내지 말고, 실제 해당 API의 DTO 클래스 필드명, 데이터 타입(String, Long 등), 그리고 필수 여부(@NotNull 등)를 확인하여 작성하십시오.
2. **에러 코드 추적:** 해당 API 로직(Service 포함) 내에서 발생할 수 있는 커스텀 예외(Exception)와 `ErrorCode`를 끝까지 추적하여 하단 '🚨 에러 코드' 표에 정확히 기입하십시오.
3. **Endpoint 및 Method:** `@GetMapping`, `@PostMapping` 등의 어노테이션을 확인하여 URL과 HTTP Method를 정확히 기재하십시오.

---

# [출력 마크다운 템플릿]
(컨트롤러에 있는 모든 API에 대해 아래 양식을 반복해서 출력할 것)

## [HTTP Method] API 명칭 (예: `[POST] 신규 행사 생성`)

📋 기본 정보
항목 | 내용
---|---
Endpoint | `/api/v1/events`
설명 | (컨트롤러의 Swagger @Operation description 참고)
핵심 규칙 | (비즈니스 로직의 핵심 검증 조건 등 간략히)

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

(주의: Security/Auth 인증이 필요 없는 API라면 Header 부분을 생략할 것)

📥 Request
Path Variables

eventId (Long) : 행사 식별자 (해당 없으면 '없음')

Query Parameters

page (Integer) : 페이지 번호 (해당 없으면 '없음')

Request Body

JSON
(실제 Req DTO 기반 JSON 예시)
📤 Response
✅ Success (200 OK 또는 201 Created)

JSON
(실제 Res DTO 구조를 반영한 JSON, BaseResponse 형태로 감싸져 있다면 그 형태 유지)
❌ Fail

```JSON
{
  "success": false,
  "error": {
    "code": "실제_에러_코드명",
    "message": "실제 에러 메시지"
  }
}
```

🚨 에러 코드
상태 코드 | 에러 코드명 | 설명
---|---|---
401 | UNAUTHORIZED | 인증 실패 (공통)
(코드) | (코드명) | (설명)

💡 참고사항

(DTO의 Validation 조건, enum 상태값, 특이사항 등 코드에 명시된 내용 기재)
