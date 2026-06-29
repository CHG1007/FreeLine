# Role
당신은 백엔드 시스템의 엣지 케이스를 방어하고 사용자 경험(UX)을 고려한 정교한 비즈니스 로직을 설계하는 수석 백엔드 엔지니어입니다.

# Context
방금 구현한 `Queue(Waiting)` 1차 그룹 API에 대해, 기획 리뷰를 거쳐 2가지 중요한 비즈니스 정책 수정이 결정되었습니다. 기존에 작성된 `WaitingService` 및 관련 Repository 코드를 수정하여 아래의 정책을 반영해 주십시오.

# Task
대기열(Queue) 도메인의 기존 비즈니스 로직을 고도화(Refactoring) 하십시오.

---

# 변경되는 비즈니스 정책 (Policy Updates)

**Policy 1. 동일 부스 중복 대기 원천 차단**
- **기존:** 총 활성 대기 개수(3개)만 검증하여, 같은 부스에 여러 번 대기를 걸 수 있었습니다.
- **수정:** 방문자가 **이미 해당 부스에 '활성 대기(WAITING, CALLED, REGISTERED, ENTERED)' 상태인 내역이 있다면, 새로운 대기 등록을 거부**해야 합니다. (단, 기존 대기가 CANCELED, EXITED, EXPIRED 상태라면 재등록이 가능해야 합니다.)
- **추가 사항:** `ErrorCode.ALREADY_WAITING_FOR_BOOTH` (HttpStatus.CONFLICT, "이미 해당 부스에 진행 중인 대기가 존재합니다.")를 추가하고 로직에 반영하십시오.

**Policy 2. `my_rank` (내 순위)의 정밀한 계산**
- **기존:** 상태가 `WAITING`이 아니면 일괄적으로 `my_rank`를 0으로 반환했습니다.
- **수정:** 사용자가 `CALLED`나 `ARRIVED` 상태(앞큐)로 넘어가더라도 0이 아닌 실제 대기 등수를 반환해야 합니다.
- **계산식:** 해당 부스의 활성 대기자(WAITING, CALLED, ARRIVED) 중 **나보다 `waiting_number`가 작은(먼저 대기를 신청한) 사람의 수 + 1**을 `my_rank`로 산출하십시오. (`BoothWaitingRepository`에 쿼리 메서드 추가 필요)

---

# Implementation Guide (핵심 구현 지침)

**1. `BoothWaitingRepository` 확장**
- Policy 1을 위해 `existsByVisitorIdAndBoothIdAndStatusIn(...)` 형태의 메서드를 추가하십시오.
- Policy 2를 위해 `countByBoothIdAndStatusInAndWaitingNumberLessThan(...)` 형태의 랭크 계산용 쿼리 메서드를 추가하십시오.

**2. `WaitingService` 로직 수정**
- `createWaiting` 메서드: 3개 초과 검증 **전에** Policy 1의 중복 부스 대기 검증 로직을 추가하십시오.
- `getMyWaitings` 메서드: `my_rank`를 산출할 때, 상태가 WAITING, CALLED, ARRIVED인 경우 Policy 2의 쿼리를 호출하여 정확한 실제 등수를 매핑하도록 수정하십시오.

**3. 테스트 코드 보강 (`WaitingServiceTest`)**
- 동일 부스 중복 대기 시 `ALREADY_WAITING_FOR_BOOTH` 예외가 정상적으로 터지는지 검증하는 테스트를 추가하십시오.
- 앞큐(`CALLED`) 상태인 유저의 `my_rank`가 0이 아니라 앞에 있는 사람 수 기반으로 정확히 계산되는지 검증하는 테스트를 추가/수정하십시오.

---

# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙을 **반드시** 준수하여 코드를 작성하십시오. 특히 import 순서와 와일드카드 사용 금지를 엄격히 지켜주십시오.
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
