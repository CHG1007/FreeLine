# Role
당신은 백엔드 시스템의 엣지 케이스를 방어하고, **크로스 도메인(Cross-Domain) 간의 상태 전이와 통합(Integration) 정합성**을 완벽하게 맞추는 수석 백엔드 엔지니어입니다.

# Context
우리는 `Queue(Waiting)` 도메인의 **3차 그룹 API (관리자 앞큐 호출, 입장 승인, 관리자 대기 취소)**를 개발하려고 합니다.
*(참고: 부스 관리자 인증은 임시로 `X-Booth-Id: {booth_id}` 헤더를 사용합니다.)*

**[크로스 도메인 워크플로우 주의사항 🚨]**
이 시스템은 다른 팀원이 만든 `QR` 도메인 API와 완벽하게 맞물려 돌아가야 합니다. 흐름은 다음과 같습니다.
1. **[Queue (본 작업)] 다음 대기자 호출:** `WAITING` ➡️ `CALLED`
2. **[QR (타 도메인 기구현)] 사용자 QR 스캔:** `CALLED`인지 검증 후 ➡️ `REGISTERED`
3. **[Queue (본 작업)] 부스 입장 처리:** `REGISTERED`인지 검증 후 ➡️ `ENTERED`
   따라서 이번에 구현할 로직들은 이 **A -> B -> A 상태 전이 파이프라인**이 절대 끊어지지 않도록, 타 도메인이 기대하는 상태값과 정확히 호환되어야 합니다.

# Task
아래 명세된 3개의 API를 타 도메인과의 호환성을 고려하여 구현해 주십시오.

---

# API 명세서

**1. 다음 대기자 호출 (앞큐 이동)**
- **Endpoint:** `PATCH /api/v1/booths/me/waitings/call`
- **Headers:** `X-Booth-Id: {booth_id}`
- **Response (Success - 200):**
    - `waiting_id`, `waiting_num`, `status`("CALLED"), `called_at`, `expires_at` 반환
- **비즈니스 규칙 (Skip 로직 핵심):**
    - 해당 부스의 `WAITING` 상태인 대기자들을 대기번호 오름차순으로 조회합니다.
    - 조회된 대기자 중, **"다른 부스에서 이미 앞큐(CALLED, REGISTERED, ENTERED) 상태인 방문자"는 건너뛰고(Skip)**, 호출 가능한 최우선 순위 1명을 찾습니다.
    - 대상자를 찾으면 상태를 `CALLED`로 변경하고, `updateCalledAt`과 `callExpiresAt`(`BoothPolicy`의 `callTtl` 분 단위 추가)을 세팅합니다.
    - 호출 가능한 대상이 없으면 `CALL_CANDIDATE_NOT_FOUND` (404) 에러를 반환합니다.

**2. 부스 입장 처리 (관리자)**
- **Endpoint:** `PATCH /api/v1/waitings/{waitingId}/admit`
- **Headers:** `X-Booth-Id: {booth_id}`
- **Response (Success - 200):**
    - `waiting_id`, `status`("ENTERED"), `entered_at` 반환
- **비즈니스 규칙 (통합 포인트):**
    - 현재 상태가 **오직 `REGISTERED` (QR 체크인 완료 상태)**인지 확인합니다. (QR 도메인 로직과의 파이프라인 연결점) 아니면 `INVALID_STATUS_FOR_ADMIT` (400) 에러.
    - 상태를 `ENTERED`로 변경하고 `updateEnteredAt` 호출.

**3. 대기 취소 / 노쇼 처리 (관리자)**
- **Endpoint:** `DELETE /api/v1/waitings/{waitingId}/admin`
- **Headers:** `X-Booth-Id: {booth_id}`
- **Response (Success - 200):** `ResponseUtils.ok(null)`
- **비즈니스 규칙:**
    - 대상 대기건이 이미 `ENTERED`, `EXITED`, `CANCELED` 상태라면 취소 불가 (`INVALID_WAITING_STATUS_FOR_CANCEL` 재사용).
    - 상태를 `CANCELED`로 변경.

---

# Implementation Guide (핵심 구현 지침)

**1. Repository 확장 (`BoothWaitingRepository`)**
- API 1(호출)을 위해, 부스의 WAITING 유저 목록을 순서대로 가져오는 쿼리와, 특정 방문자가 현재 다른 부스에서 앞큐 상태인지 검사하는 쿼리(`existsByVisitorIdAndBoothIdNotAndStatusIn`)를 적극 활용하십시오.

**2. Service 계층 (`WaitingService`)**
- `callNextWaiting` 로직 작성 시, `List<BoothWaiting>`을 순회하며 앞큐 상태가 아닌 첫 번째 방문자를 찾아 `CALLED` 처리하는 'Skip' 로직을 스트림(Stream)이나 반복문으로 깔끔하게 구현하십시오.
- 모든 상태 변경 시 영속성 컨텍스트(Dirty Checking)를 활용하십시오.

**3. ErrorCode 보강**
- `CALL_CANDIDATE_NOT_FOUND` (404, "호출 가능한 대기자가 없습니다.")
- `INVALID_STATUS_FOR_ADMIT` (400, "도착 확인(REGISTERED)이 완료된 대기만 입장 처리할 수 있습니다.")

**4. 통합 테스트 코드 보강 (`WaitingServiceTest`)**
- **[Skip 로직 테스트]:** 호출(Call) API 테스트 시, 선두 대기자가 다른 부스에서 ENTERED 상태일 때 해당 유저를 건너뛰고 2번째 유저가 호출되는지 반드시 검증하십시오.
- **[크로스 도메인 상태 검증 테스트]:** 입장(Admit) 처리 시 상태가 `WAITING`이거나 `CALLED`인 채로 요청하면 에러가 나고, 오직 `REGISTERED`(QR 체크인 후 상태)일 때만 통과하는지 명시적으로 테스트하십시오.

---

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드 사용 금지를 엄격히 지켜주십시오.
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[Freeline.md](../../Freeline.md)
