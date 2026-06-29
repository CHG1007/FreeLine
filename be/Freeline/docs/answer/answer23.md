# prompt23 실행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt23.md`의 요구사항에 따라 `Queue(Waiting)` 도메인의 2차 그룹 API 3종을 구현했다.

이번 작업의 목표는 관람객이 자신의 대기 건을 직접 제어할 수 있도록 아래 기능을 서버에서 정확하게 보장하는 것이었다.

1. 대기 취소
2. 대기 순번 1칸 미루기
3. 체험 종료 및 퇴장 처리

핵심은 단순 엔드포인트 추가가 아니라, `X-Visitor-Id` 기반 본인 검증, 상태 전이 제한, `BoothPolicy.deferLimit` 기반 미루기 제한, 바로 뒷사람과의 `waitingNumber` 교환, 그리고 이 전부를 서비스 레이어 테스트로 검증 가능한 상태로 만드는 것이었다.

---

## 2. 구현 요구사항 해석

### 2.1 본인 대기 건 검증

프롬프트는 모든 제어 API에서 먼저 `Waiting` 엔티티를 조회하고 `X-Visitor-Id`와 소유자를 검증하라고 요구했다.

이에 따라 `WaitingService` 내부에 공통 로직을 만들었다.

- `getWaitingEntity(waitingId)`
- `validateWaitingOwner(waiting, visitorId)`

소유자가 다르면 `WAITING_ACCESS_DENIED (403)`를 발생시키도록 구현했다.

### 2.2 대기 취소 정책

취소 API는 아래 상태만 금지하도록 구현했다.

- `EXITED`
- `EXPIRED`
- `CANCELED`

즉, 프롬프트 명세 그대로 "이미 종료된 상태"만 차단했다. 성공 시에는 상태를 `CANCELED`로 바꾸고 `exitedAt`을 현재 시각으로 갱신했다.

시간 기록은 프로젝트 전반의 시간 일관성을 위해 `LocalDateTime.now()` 대신 기존 유틸인 `TimeUtils.nowDateTime()`을 사용했다.

### 2.3 순번 미루기 정책

미루기 API는 다음 순서로 검증되도록 작성했다.

1. 대기 건 조회
2. 본인 여부 검증
3. 현재 상태가 `WAITING`인지 확인
4. `deferLimit` 초과 여부 확인
5. 바로 뒷사람 존재 여부 확인
6. 두 사람의 `waitingNumber` 교환
7. 내 `deferCount` 1 증가
8. 새 순번과 남은 미루기 횟수 반환

바로 뒷사람 조회는 프롬프트에서 요구한 repository 메서드를 그대로 추가해서 해결했다.

`findFirstByBoothIdAndStatusAndWaitingNumberGreaterThanOrderByWaitingNumberAsc(...)`

이 메서드는 "나보다 번호가 큰 사람 중 가장 번호가 작은 1명"을 정확히 찾아주므로, 1칸 뒤로만 미루는 정책을 자연스럽게 만족한다.

### 2.4 퇴장 처리 정책

퇴장 API는 `ENTERED` 상태에서만 허용했다. 다른 상태에서 요청하면 `INVALID_WAITING_STATUS_FOR_EXIT (400)` 예외를 던지도록 구현했다.

성공 시에는

- 상태를 `EXITED`로 변경
- `exitedAt` 기록
- 응답 DTO 반환

흐름으로 처리했다.

---

## 3. 코드 수정 내역

### 3.1 `ErrorCode` 확장

파일:

- `src/main/java/com/freeline/common/error/ErrorCode.java`

추가한 에러 코드는 아래 6개다.

- `WAITING_ACCESS_DENIED`
- `INVALID_WAITING_STATUS_FOR_CANCEL`
- `INVALID_WAITING_STATUS_FOR_EXIT`
- `INVALID_WAITING_STATUS_FOR_POSTPONE`
- `POSTPONE_LIMIT_EXCEEDED`
- `CANNOT_POSTPONE_LAST_IN_LINE`

프롬프트의 HTTP status와 메시지를 그대로 반영했다.

### 3.2 `BoothWaitingRepository` 확장

파일:

- `src/main/java/com/freeline/domain/booth/repository/BoothWaitingRepository.java`

추가 메서드:

```java
Optional<BoothWaiting> findFirstByBoothIdAndStatusAndWaitingNumberGreaterThanOrderByWaitingNumberAsc(
        Long boothId,
        WaitingStatus status,
        Integer waitingNumber
);
```

이 메서드가 미루기 로직의 핵심 조회 포인트다.

### 3.3 `BoothWaiting` 엔티티 보강

파일:

- `src/main/java/com/freeline/domain/booth/entity/BoothWaiting.java`

Dirty Checking 기반으로 상태를 바꾸기 위해 아래 메서드를 추가했다.

- `updateWaitingNumber(Integer waitingNumber)`
- `increaseDeferCount()`

서비스에서 JPA 영속 엔티티 두 개의 `waitingNumber`만 교환하면 트랜잭션 종료 시점에 자동 반영되도록 구성했다.

### 3.4 응답 DTO 추가

새 파일:

- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingPostponeResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingExitResDto.java`

반환 필드는 프롬프트 명세에 맞췄다.

`WaitingPostponeResDto`

- `waiting_id`
- `new_rank`
- `remaining_postpone_count`

`WaitingExitResDto`

- `waiting_id`
- `status`
- `exited_at`

### 3.5 `WaitingConverter` 확장

파일:

- `src/main/java/com/freeline/domain/waiting/converter/WaitingConverter.java`

새 DTO를 만들기 위한 변환 메서드를 추가했다.

- `toWaitingPostponeResDto(...)`
- `toWaitingExitResDto(...)`

### 3.6 `WaitingController` 엔드포인트 추가

파일:

- `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`

추가한 API는 아래와 같다.

1. `DELETE /api/v1/waitings/{waitingId}`
2. `PATCH /api/v1/waitings/{waitingId}/postpone`
3. `PATCH /api/v1/waitings/{waitingId}/exit`

응답은 기존 프로젝트 패턴에 맞게 모두 `ResponseUtils`를 사용했다.

- 취소: `ResponseUtils.ok(null)`
- 미루기: `ResponseUtils.ok(responseDto)`
- 퇴장: `ResponseUtils.ok(responseDto)`

### 3.7 `WaitingService` 핵심 구현

파일:

- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`

이번 작업의 핵심 로직은 이 파일에 집중되어 있다.

#### 1. 취소 로직 추가

- `cancelWaiting(waitingId, visitorId)`

처리 내용:

- 대기 건 조회
- 소유자 검증
- 종료 상태인지 검증
- `CANCELED` 전이
- `exitedAt` 기록

#### 2. 미루기 로직 추가

- `postponeWaiting(waitingId, visitorId)`

처리 내용:

- 대기 건 조회
- 소유자 검증
- `WAITING` 상태 검증
- `deferLimit` 확인
- 바로 뒷사람 조회
- 두 엔티티의 `waitingNumber` 교환
- `deferCount` 증가
- `resolveMyRank(waiting)` 재사용

특히 새 순번 계산은 프롬프트 지시대로 기존 `resolveMyRank`를 재사용했다.

#### 3. 퇴장 로직 추가

- `exitWaiting(waitingId, visitorId)`

처리 내용:

- 대기 건 조회
- 소유자 검증
- `ENTERED` 상태 검증
- `EXITED` 전이
- `exitedAt` 기록

#### 4. 공통 보조 메서드 추가

- `getWaitingEntity(...)`
- `validateWaitingOwner(...)`
- `validatePostponeStatus(...)`
- `resolveDeferLimit(...)`
- `swapWaitingNumbers(...)`

### 3.8 `postponeAvailable` 정책 정렬

기존 `getMyWaitings()` 내부 `isPostponeAvailable()`은 `CALLED` 상태를 기준으로 동작하고 있었다.

하지만 이번 프롬프트에서 미루기 허용 상태는 명확히 `WAITING` only 이므로, 이 값도 함께 정렬했다.

즉, 이제 `postponeAvailable`은 다음일 때만 `true`가 된다.

1. 현재 상태가 `WAITING`
2. `deferCount < deferLimit`

이 변경은 실제 API 정책과 목록 응답의 의미를 일치시키기 위한 수정이다.

### 3.9 `waitingId` 미존재 처리

프롬프트에는 별도의 `WAITING_NOT_FOUND` 코드가 정의되어 있지 않았다.

따라서 이번 구현에서는 `Waiting` 조회 실패 시 기존 공통 에러 코드인 `ErrorCode.NOT_FOUND`를 사용했다. 이 부분은 추후 대기 도메인 전용 not-found 메시지가 필요해지면 별도 코드로 분리하는 것이 좋다.

---

## 4. 테스트 보강 내역

파일:

- `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

이번에는 기존 테스트를 유지하면서, 프롬프트가 요구한 2차 API 시나리오를 모두 추가했다.

### 4.1 추가한 취소 테스트

1. `cancelWaiting_success()`
2. `cancelWaiting_fail_whenAccessDenied()`
3. `cancelWaiting_fail_whenStatusAlreadyClosed()`

검증 포인트:

- 상태가 `CANCELED`로 바뀌는지
- `exitedAt`이 기록되는지
- 본인 대기 건이 아니면 거부되는지
- 종료 상태는 재취소 불가한지

### 4.2 추가한 미루기 테스트

1. `postponeWaiting_success()`
2. `postponeWaiting_fail_whenLastInLine()`
3. `postponeWaiting_fail_whenLimitExceeded()`

검증 포인트:

- 바로 뒷사람과 `waitingNumber`가 실제로 swap 되는지
- 내 `deferCount`가 증가하는지
- `remainingPostponeCount`가 정확한지
- 맨 뒤에서는 예외가 나는지
- 미루기 횟수 초과 시 바로 차단되는지

### 4.3 추가한 퇴장 테스트

1. `exitWaiting_success()`
2. `exitWaiting_fail_whenInvalidStatus()`

검증 포인트:

- `ENTERED -> EXITED` 전이가 정확한지
- `exitedAt`이 내려가는지
- `WAITING` 같은 잘못된 상태에서는 거부되는지

### 4.4 함께 유지한 기존 테스트

기존 1차 API 관련 테스트도 그대로 유지했다.

- 대기 등록 성공
- 동일 부스 중복 대기 차단
- 활성 대기 3건 초과 차단
- 내 대기 목록 조회
- 예상 대기 시간 조회
- 부스 미존재 조회 실패

즉, 이번 작업은 기존 기능을 깨뜨리지 않으면서 2차 제어 기능을 덧붙이는 방식으로 검증 범위를 넓혔다.

---

## 5. 실행 및 검증 결과

실행한 명령:

```powershell
./gradlew test --tests com.freeline.domain.waiting.service.WaitingServiceTest
./gradlew checkstyleMain checkstyleTest
./gradlew test
```

실행 결과:

- `WaitingServiceTest` 통과
- `checkstyleMain`, `checkstyleTest` 통과
- 전체 테스트 통과

따라서 이번 구현은

1. 컴파일 가능하고
2. 서비스 단위 테스트로 주요 정책이 검증되었으며
3. 스타일 규칙도 통과한 상태

임을 확인했다.

---

## 6. 변경 파일 목록

### 수정 파일

- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/main/java/com/freeline/domain/booth/entity/BoothWaiting.java`
- `src/main/java/com/freeline/domain/booth/repository/BoothWaitingRepository.java`
- `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`
- `src/main/java/com/freeline/domain/waiting/converter/WaitingConverter.java`
- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
- `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

### 추가 파일

- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingPostponeResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingExitResDto.java`

---

## 7. 최종 정리

이번 prompt23 작업으로 대기열 제어 기능이 실사용 가능한 수준으로 확장되었다.

1. 관람객은 이제 자신의 대기를 직접 취소할 수 있다.
2. `WAITING` 상태에서는 정책 범위 안에서 순번을 한 칸 뒤로 미룰 수 있다.
3. 체험 종료 시 `ENTERED` 상태를 정상적으로 `EXITED`로 마감할 수 있다.
4. 각 기능은 본인 검증, 상태 검증, 횟수 검증을 모두 포함한다.
5. 서비스 테스트와 체크스타일까지 통과해 현재 저장소 기준으로 안정적으로 반영되었다.

특히 이번 변경은 단순 API 추가가 아니라, 상태 전이 규칙과 사용자 자기 제어 권한을 도메인 로직으로 명시했다는 점에서 의미가 있다. 이후 컨트롤러 통합 테스트나 API 문서 자동화가 필요해지더라도 현재 구조를 기반으로 자연스럽게 확장할 수 있다.
