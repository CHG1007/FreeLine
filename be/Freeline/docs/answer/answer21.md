# prompt21 실행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt21.md`의 요구사항에 따라, 직전 단계에서 구현한 `Queue(Waiting)` 1차 API의 비즈니스 로직을 고도화했다. 이번 작업의 핵심은 아래 두 가지 정책 변경을 기존 코드에 정확히 반영하는 것이었다.

1. 동일 부스에 이미 활성 대기가 있으면 신규 대기 등록을 거부
2. `my_rank`를 단순 `WAITING` 전용 값이 아니라 앞큐(`CALLED`, 현재 프로젝트 상태값 기준 `REGISTERED`)까지 포함한 실제 순번으로 계산

이번 작업은 이미 존재하는 `WaitingService`, `BoothWaitingRepository`, `WaitingServiceTest`를 직접 수정하는 방식으로 진행했다. 새 도메인을 추가하는 작업이 아니라 기존 구현의 정책 정밀도를 높이는 리팩터링 작업에 해당한다.

---

## 2. 반영한 정책 변경

### 2.1 Policy 1. 동일 부스 중복 대기 차단

기존 구현은 방문자의 전체 활성 대기 수가 3개 이상인지 여부만 검증하고 있었다. 이 구조에서는 같은 부스에 대해 중복으로 여러 건의 대기를 생성할 수 있었다.

이번 수정에서는 `createWaiting` 실행 시 아래 순서로 검증되도록 바꿨다.

1. 부스 존재 여부 확인
2. 동일 방문자가 동일 부스에 활성 대기 중인지 확인
3. 전체 활성 대기 수가 3개 이상인지 확인

즉, 이제는 아래 상태 중 하나라도 해당 부스에 존재하면 신규 등록이 즉시 차단된다.

- `WAITING`
- `CALLED`
- `REGISTERED`
- `ENTERED`

반대로 아래 상태는 활성 대기로 보지 않으므로 재등록이 가능하다.

- `CANCELED`
- `EXITED`
- `EXPIRED`

이 변경으로 동일 부스 중복 대기를 원천 차단할 수 있게 되었고, 사용자 입장에서는 실수로 같은 부스에 중복 신청하는 UX 문제도 줄어들게 된다.

### 2.2 Policy 2. `my_rank` 정밀 계산

기존 구현에서는 `resolveMyRank()`가 `WAITING` 상태일 때만 순번을 계산했고, `CALLED`나 `REGISTERED` 상태는 무조건 `0`으로 내려주고 있었다.

하지만 실제 UX 관점에서는 앞큐 상태로 넘어간 사용자도 "내가 몇 번째였는지" 혹은 "앞에 몇 팀이 있었는지"가 유지되어야 한다. 그래서 이번에는 `my_rank` 계산 기준을 다음처럼 바꿨다.

- 순번 계산 대상 상태: `WAITING`, `CALLED`, `REGISTERED`
- 계산식: 같은 부스에서 위 상태들 중 `waiting_number`가 나보다 작은 사람 수 + 1

즉, 내 상태가 `WAITING`이든 `CALLED`든 `REGISTERED`든 실제 대기 신청 순서 기준으로 등수를 계산하게 된다. `ENTERED`, `EXITED`, `EXPIRED`, `CANCELED`처럼 이미 대기 흐름에서 벗어난 상태는 계속 `0`으로 처리했다.

프롬프트에는 `ARRIVED` 표현이 있었지만, 현재 프로젝트의 실제 enum에는 `ARRIVED`가 없고 그 역할을 가장 가깝게 수행하는 상태가 `REGISTERED`이므로, 이 프로젝트의 기존 모델에 맞춰 `REGISTERED`를 앞큐 포함 상태로 해석해 반영했다.

---

## 3. 코드 수정 내역

### 3.1 `ErrorCode` 확장

파일:

- `src/main/java/com/freeline/common/error/ErrorCode.java`

추가한 코드:

- `ALREADY_WAITING_FOR_BOOTH`
- HTTP 상태: `409 CONFLICT`
- 메시지: `"이미 해당 부스에 진행 중인 대기가 존재합니다."`

이 에러 코드는 동일 부스 중복 대기 차단 정책을 위한 전용 예외 코드다.

### 3.2 `BoothWaitingRepository` 확장

파일:

- `src/main/java/com/freeline/domain/booth/repository/BoothWaitingRepository.java`

추가/수정한 메서드:

1. 중복 부스 대기 검사용

```java
boolean existsByVisitorIdAndBoothIdAndStatusIn(
        Long visitorId,
        Long boothId,
        Collection<WaitingStatus> statuses
);
```

2. 정밀 `my_rank` 계산용

```java
long countByBoothIdAndStatusInAndWaitingNumberLessThan(
        Long boothId,
        Collection<WaitingStatus> statuses,
        Integer waitingNumber
);
```

기존에는 `WAITING` 상태 전용의 `countByBoothIdAndStatusAndWaitingNumberLessThanEqual(...)` 메서드를 사용하고 있었는데, 이번 정책에서는 여러 상태를 동시에 대상으로 삼아야 하므로 `statusIn` 기반으로 구조를 바꿨다.

### 3.3 `WaitingService` 리팩터링

파일:

- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`

핵심 수정 포인트는 아래와 같다.

#### 1. 상태 그룹 상수 분리

기존에는 활성 대기 상태와 앞큐 상태만 있었는데, 이번에는 순번 계산 전용 상태 집합도 추가했다.

- `ACTIVE_WAITING_STATUSES`
  - `WAITING`, `CALLED`, `REGISTERED`, `ENTERED`
- `FRONT_QUEUE_STATUSES`
  - `CALLED`, `REGISTERED`
- `RANKED_WAITING_STATUSES`
  - `WAITING`, `CALLED`, `REGISTERED`

이렇게 상태 그룹을 분리한 이유는 "활성 여부", "앞큐 여부", "순위 계산 대상 여부"가 완전히 같은 개념이 아니기 때문이다.

#### 2. `createWaiting()` 검증 순서 변경

기존:

1. 부스 확인
2. 전체 활성 대기 3개 초과 검증

변경 후:

1. 부스 확인
2. 동일 부스 활성 대기 중복 검증
3. 전체 활성 대기 3개 초과 검증

이 순서 변경은 프롬프트 지시사항 그대로 반영한 것이다. 같은 부스에 이미 대기 중인 사용자는, 총 활성 대기 개수와 무관하게 먼저 중복 에러를 받아야 한다.

#### 3. `validateDuplicateWaitingAtBooth()` 추가

이 메서드는 다음 repository 메서드를 사용한다.

```java
existsByVisitorIdAndBoothIdAndStatusIn(visitorId, boothId, ACTIVE_WAITING_STATUSES)
```

`true`이면 `WaitingException(ErrorCode.ALREADY_WAITING_FOR_BOOTH)`를 발생시키도록 구현했다.

#### 4. `resolveMyRank()` 계산식 수정

기존 로직:

- `WAITING` 상태만 계산
- `countByBoothIdAndStatusAndWaitingNumberLessThanEqual(...)`

변경 로직:

- `WAITING`, `CALLED`, `REGISTERED` 상태만 계산
- `countByBoothIdAndStatusInAndWaitingNumberLessThan(...) + 1`

즉, 정확한 계산식은 아래와 같다.

```java
앞에 있는 사람 수 + 1
```

이 방식은 프롬프트에서 요구한 비즈니스 식과 정확히 일치한다.

---

## 4. 테스트 보강 내역

파일:

- `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

이번 작업에서는 테스트 파일을 기존 정책에 맞게 재구성했고, 특히 프롬프트에서 요구한 두 시나리오를 명시적으로 검증했다.

### 4.1 추가한 핵심 테스트

1. `createWaiting_fail_whenAlreadyWaitingAtSameBooth()`

- 동일 방문자가 동일 부스에 활성 대기를 가진 경우
- `ALREADY_WAITING_FOR_BOOTH` 예외가 발생하는지 검증
- 추가로, 이 경우 전체 활성 대기 수 검증이 호출되지 않는 것도 `Mockito.never()`로 확인

2. `getMyWaitings_success()`

- `WAITING` 상태 대기 1건과 `CALLED` 상태 대기 1건을 준비
- `CALLED` 상태 사용자의 `my_rank`가 `0`이 아니라 실제 앞 사람 수 기반으로 계산되는지 확인
- 이번 테스트에서는 `CALLED` 상태 대기의 앞에 1명이 있는 것으로 가정해서 `my_rank == 2`가 되도록 검증

### 4.2 유지한 기존 테스트

아래 기존 시나리오는 계속 유지했다.

- 대기 등록 성공
- 활성 대기 3개 초과 시 예외 발생
- 예상 대기 시간 조회 성공
- 부스 없을 때 예상 대기 시간 조회 실패

즉, 이번 리팩터링은 새 정책 검증을 추가하면서도 기존 1차 API의 기본 동작 검증은 그대로 유지하는 방향으로 정리했다.

---

## 5. 검증 결과

실행한 명령은 아래와 같다.

```powershell
./gradlew test --tests com.freeline.domain.waiting.service.WaitingServiceTest
./gradlew checkstyleMain checkstyleTest
./gradlew test
```

실행 결과:

- `WaitingServiceTest` 통과
- `checkstyleMain`, `checkstyleTest` 통과
- 전체 테스트 통과

따라서 이번 정책 리팩터링이 현재 저장소 기준 기존 테스트를 깨뜨리지 않는 상태임을 확인했다.

---

## 6. 변경 파일 목록

### 수정 파일

- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/main/java/com/freeline/domain/booth/repository/BoothWaitingRepository.java`
- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
- `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

이번 prompt21 작업에서는 새 파일을 추가로 만들지 않고, 기존 구조를 직접 리팩터링하는 방식으로 변경 범위를 최소화했다.

---

## 7. 최종 정리

이번 작업으로 대기열 1차 API의 비즈니스 정책이 한 단계 정교해졌다.

1. 동일 부스 중복 대기를 서버 레벨에서 차단할 수 있게 되었고
2. 앞큐 상태 사용자도 `my_rank`를 실제 순번 기준으로 확인할 수 있게 되었으며
3. 이 두 정책 모두 서비스 레이어 테스트로 검증 가능한 상태가 되었다.

특히 이번 수정은 단순 예외 추가 수준이 아니라, 활성 상태와 순번 계산 대상 상태를 분리해서 모델링했다는 점에서 이후 호출, 입장, 미루기 같은 2차 대기열 기능으로 확장하기 좋은 구조로 정리되었다.
