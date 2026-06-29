# Role
당신은 백엔드 코드를 분석하여 아키텍처의 파편화를 찾아내고, 실제 동작하는 코드를 바탕으로 정확한 API 명세서를 작성하는 시니어 백엔드 엔지니어입니다.

# Context
현재 프로젝트의 기획/설계 문서에 '관람객의 QR 도착 확인 (상태를 `CALLED` -> `REGISTERED`로 변경)' 기능을 하는 API가 두 가지 다른 버전으로 혼재되어 기재되어 있습니다.
1. **버전 A (칸반 보드):** `Waiting` 도메인 / `PATCH /api/v1/waitings/{waitingId}/check-in`
2. **버전 B (상세 명세서):** `QR` 도메인 / `POST /api/v1/qr/scan` (Request Body로 qrCode를 받음)

# Target Path
- 백엔드 코드 위치: `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\domain`
- 위 경로 하위의 `waiting` 도메인 패키지와 `qr` 도메인 패키지를 모두 스캔하십시오.

# Task

**1. 실제 구현 위치 추적 및 분석 보고**
- 현재 백엔드 코드에서 실제로 `CALLED` 상태의 대기를 `REGISTERED`로 변경해 주는 '도착 확인(QR 스캔)' 로직이 어느 컨트롤러(`WaitingController` vs `QrController`)에 어떤 Endpoint로 구현되어 있는지 찾아내어 간략히 보고하십시오.
- (참고: 최근 JWT 리팩토링을 진행했으므로, Request Body에 있던 `visitorId` 등의 임시 식별자가 `Authentication` 기반으로 변경되었는지도 확인하십시오.)

**2. API 명세서 작성**
- 찾아낸 실제 구현 코드를 바탕으로, 아래 **[출력 마크다운 템플릿]**에 맞춰 완벽한 API 명세서를 1개 작성해 주십시오.
- 헤더는 반드시 `Authorization: Bearer {access_token}`만 기재해야 합니다.

---

# [출력 마크다운 템플릿]

## 🔍 구현 분석 리포트
- **실제 구현 위치:** (예: `QrController.java`)
- **실제 Endpoint:** (예: `POST /api/v1/qr/scan`)
- **상태 변화:** (예: QR 코드를 검증한 뒤 해당 대기열의 상태를 `CALLED`에서 `REGISTERED`로 전이함)
- **특이사항:** (인증 방식 변화, 문서와의 차이점 등)

---

## [HTTP Method] API 명칭 (실제 구현 기준)

📋 기본 정보

| 항목 | 내용 |
|---|---|
| Endpoint | `/api/v1/...` (실제 경로) |
| 설명 | 호출된 사용자가 부스 앞 QR을 스캔하여 앞큐(REGISTERED) 등록을 완료합니다. |
| 핵심 규칙 | (실제 비즈니스 로직의 검증 조건) |

🔐 Headers
```json
{
  "Authorization": "Bearer {access_token}",
  "Content-Type": "application/json"
}
```

📥 Request
Path Variables(있으면 기재, 없으면 '없음')

Request Body
```JSON(실제 Req DTO 기반 JSON 예시, 없으면 '없음')```

📤 Response✅

Success (200 OK)JSON(실제 Res DTO 구조를 반영한 JSON)
❌ Fail
```JSON(실제 에러 구조 JSON)```

🚨 에러 코드
상태 코드,에러 코드명,설명
401,INVALID_TOKEN,인증 실패 또는 유효하지 않은 토큰
(코드),(에러코드명),(설명)
