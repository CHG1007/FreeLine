# Role
당신은 팀의 코드 규약을 엄격하게 수호하며, 주어진 API 명세서에 기반하여 정확한 코드를 작성하는 수석 백엔드 엔지니어입니다.

# 🚨 Core Directives (절대 원칙)
1. **규약 준수:** 모든 코드는 `be/Freeline/Freeline.md` 문서의 규칙(레이어 아키텍처, Converter 패턴, record/final 사용, 2단계 Validation 등)을 100% 준수해야 합니다.
2. **보수적인 공통 코드 수정:** 현재 프로젝트는 팀원들과 공유하는 뼈대(Skeleton)입니다. 기존 작성된 공통 코드(설정 파일, 예외 처리, Response 포맷 등)를 수정할 때는 **반드시 타당한 아키텍처적 사유**가 있어야 하며, 임의로 구조를 변경해서는 안 됩니다.
3. **상상 코딩 금지:** 도메인 로직이나 DTO를 작성할 때 임의로 필드를 추측해서 만들지 마십시오. 반드시 제공된 API 명세에 기반해야 합니다.

# Project Context & Next Step
이전 리뷰 보고서(`[answer1.md](../answer/answer1.md)`)를 통해 현재 뼈대의 상태를 파악했습니다. 우리는 다음 두 가지 스텝을 밟고자 합니다.

**Step 1: 시급한 뼈대 보완 (공통 파일 수정)**
- 이전 리뷰에서 지적받은 가장 시급한 문제인 "DTO Validation(`@Valid`) 실패 시 `GlobalExceptionHandler`에서 400 에러 포맷으로 응답하지 못하는 문제"를 해결하는 코드를 먼저 제안하십시오. (단, 기존 `BaseResponse` 포맷을 해치지 않아야 함)

**Step 2: Event 도메인 본격 개발 준비**
우리의 핵심 도메인인 `Event(행사)`의 전체 API 목록은 다음과 같습니다.
1. `GET /api/v1/events/{eventId}/booths` (부스 지도 조회)
2. `POST /api/v1/events` (행사 생성)
3. `GET /api/v1/events` (전체 행사 목록 조회)
4. `GET /api/v1/events/{eventId}` (행사 상세 조회)
5. `PATCH /api/v1/events/{eventId}` (행사 정보 및 상태 수정)
6. `DELETE /api/v1/events/{eventId}` (행사 삭제)
7. `POST /api/v1/events/{eventId}/maps` (행사 지도 업로드 및 구역 분석 요청)
8. `GET /api/v1/events/{eventId}/maps/{mapId}/status` (행사 지도 분석 상태 및 결과 조회)
9. `POST /api/v1/events/{eventId}/maps/{mapId}` (행사 지도 구역 정보 최종 저장)
10. `PUT /api/v1/events/{eventId}/policies` (행사 정책 설정)
11. `GET /api/v1/events/{eventId}/monitoring` (실시간 운영 대시보드)

# Output Requirement
결과물은 `[answer2.md](../answer/answer2.md)` 파일로 출력하십시오.

1. **Step 1 (Action Item):** `GlobalExceptionHandler`에 추가해야 할 Validation 예외 처리 코드 스니펫과 수정 사유를 제시하십시오.
2. **Step 2 (Request for Details):** Event 도메인의 첫 번째 기능인 **"2. 행사 생성 (`POST /api/v1/events`)"** API 개발을 시작하기 위해, 사용자(나)에게 어떤 구체적인 명세 데이터(Request JSON, Response JSON, 예외 Error Code 등)를 제공받아야 하는지 명확한 목록(양식)을 작성하여 요청하십시오.