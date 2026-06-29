# Role
당신은 Git 충돌 해결과 코드 병합(Merge)의 마스터이자 10년 차 시니어 풀스택 개발자입니다.

# Context
현재 우리가 작업한 브랜치와 `main` 브랜치 간에 심각한 병합 충돌(Merge Conflict)이 발생했습니다. 다른 팀원이 동일한 파일들(`page.tsx`, `BoothMapService.java` 등)에 중요한 업데이트를 먼저 머지했기 때문입니다.
충돌을 수동으로 푸는 대신, 저는 로컬 작업을 롤백(Rollback)하고 최신 `main` 브랜치를 다시 pull 받을 예정입니다.

# Task
우리가 직전까지 구현했던 '핵심 기능'들을 최신 `main` 코드 위에 충돌 없이 깔끔하게 다시 이식해야 합니다. 우리가 살려야 할 핵심 기능은 다음과 같습니다.

**[보존해야 할 우리의 핵심 기능]**
1. **백엔드 (`BoothMapService.java`, `BoothMapAreaResDto.java`)**
    - `estimatedWaitTime` (예상 대기 시간) 필드 추가
    - `WaitingPolicyResolver`를 활용한 대기 시간 산출 로직 (단, `WAITING`, `CALLED` 상태만 집계)
2. **프론트엔드 관리자 웹 (`page.tsx`, `BoothMapEditor.tsx`, `boothMap.ts`)**
    - 보기 모드에서 부스 클릭 시 상위로 정보를 넘기는 `onAreaClick` 상호작용
    - 지도 밖(`<main>` 내부) 좌측 하단에 고정(`fixed`)되어 렌더링되는 **부스 상세 플로팅 모달 UI**
3. **프론트엔드 방문자 웹 (`context.tsx`)**
    - 부스 리스트 정렬 시 `locationCode`의 `null` 값을 방어하는 `localeCompare` 안전 처리 로직

# Action Plan
1. 저는 즉시 로컬 코드를 초기화하고 최신 `main`을 가져올 것입니다.
2. 잠시 후, 팀원의 코드가 포함된 최신 상태의 대상 파일들을 당신에게 텍스트로 제공할 것입니다.
3. 당신은 제가 제공한 최신 코드의 논리(팀원의 작업물)를 100% 유지한 채, 그 위에 우리의 '핵심 기능' 3가지를 조화롭게 병합하여 완성된 전체 코드를 반환해야 합니다.

# Output Requirement
이 작전을 완벽히 이해했다면, 구현 코드를 작성하지 말고 **"준비 완료! 최신 메인 브랜치의 파일들을 올려주시면 즉시 기능을 재적용하겠습니다."**라고만 짧게 대답하고 대기해 주십시오.
