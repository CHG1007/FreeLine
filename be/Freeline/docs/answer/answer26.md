# prompt26 실행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt26.md` 요구사항에 따라 `Queue(Waiting)` 3차 그룹 API를 구현했다.

이번 작업의 목표는 단순히 관리자용 API 3개를 추가하는 것이 아니라, 이미 구현되어 있는 `QR` 도메인과 상태 전이 파이프라인이 끊기지 않도록 `Waiting` 도메인의 상태 변경 로직을 정확히 연결하는 것이었다.

이번에 구현한 관리자 API는 아래 3개다.

1. 다음 대기자 호출: `WAITING -> CALLED`
2. 부스 입장 처리: `REGISTERED -> ENTERED`
3. 관리자 대기 취소: 상태 조건 만족 시 `CANCELED`

특히 핵심 통합 흐름은 아래와 같이 맞췄다.

1. `Waiting` 도메인 호출 API가 대기자를 `CALLED`로 전이
2. `QR` 도메인 스캔 API가 `CALLED` 상태만 받아 `REGISTERED`로 전이
3. 이번에 구현한 관리자 입장 API가 `REGISTERED` 상태만 받아 `ENTERED`로 전이

즉, 이번 작업은 `Waiting -> QR -> Waiting` 흐름을 완성하는 작업이었다.

---

## 2. 통합 관점에서의 핵심 해석

### 2.1 `callTtl` 문구와 실제 프로젝트 필드 간의 차이

프롬프트에는 `BoothPolicy`의 `callTtl`을 "분 단위"로 더하라고 적혀 있었지만, 실제 프로젝트 구조는 그렇게 되어 있지 않았다.

확인 결과:

- `BoothPolicy` 실제 필드명은 `callValidTime`
- `ddl.sql`의 기본값은 `180`
- `BoothResDto`, `EventPolicyReqDto` 설명도 모두 "초" 기준
- `QrService.resolveWaitingCallExpiresAt()`도 `plusSeconds(callValidTime)`로 동작

따라서 이번 구현에서는 프롬프트 문구를 그대로 따라 분 단위 계산을 하면 오히려 `QR` 도메인과 충돌하게 된다.

그래서 이번 작업에서는 **QR 도메인과의 실제 정합성을 우선**하여, 호출 만료 시각을 `callValidTime` **초 단위**로 계산하도록 구현했다. 이 판단이 이번 작업의 가장 중요한 통합 포인트였다.

### 2.2 관리자 인증 헤더 해석

관리자 API는 임시 인증으로 `X-Booth-Id`를 사용하므로, 단순 상태 검증만 하는 것이 아니라 **해당 대기 건이 정말 그 부스 소속인지**도 확인해야 한다.

그래서 `waiting.getBoothId()`와 헤더의 `boothId`를 비교하는 검증을 추가했다. 일치하지 않으면 공통 `ACCESS_DENIED`로 거부하도록 처리했다.

이 검증이 없으면 다른 부스 관리자가 타 부스 대기를 입장 처리하거나 취소할 수 있는 보안 구멍이 생긴다.

---

## 3. 구현 내용

### 3.1 `ErrorCode` 확장

파일:

- `src/main/java/com/freeline/common/error/ErrorCode.java`

추가한 코드:

- `CALL_CANDIDATE_NOT_FOUND` (404)
- `INVALID_STATUS_FOR_ADMIT` (400)

기존 코드 재사용:

- 관리자 취소의 상태 예외는 `INVALID_WAITING_STATUS_FOR_CANCEL` 재사용
- 부스 불일치 접근은 공통 `ACCESS_DENIED` 재사용

즉, 이번 작업은 필요한 신규 에러만 최소 추가하고, 기존 공통/대기 예외 코드를 최대한 재활용하는 방향으로 정리했다.

### 3.2 응답 DTO 추가

새 파일:

- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingCallResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingAdmitResDto.java`

반환 필드:

`WaitingCallResDto`

- `waiting_id`
- `waiting_num`
- `status`
- `called_at`
- `expires_at`

`WaitingAdmitResDto`

- `waiting_id`
- `status`
- `entered_at`

두 DTO 모두 기존 Waiting DTO 스타일에 맞춰 `record + @Builder + @JsonNaming(SnakeCase)` 구조로 작성했다.

### 3.3 `WaitingConverter` 확장

파일:

- `src/main/java/com/freeline/domain/waiting/converter/WaitingConverter.java`

추가한 변환 메서드:

- `toWaitingCallResDto(...)`
- `toWaitingAdmitResDto(...)`

응답 조립 로직을 서비스에 직접 넣지 않고 기존 패턴대로 converter로 분리했다.

### 3.4 `WaitingController` API 확장

파일:

- `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`

추가한 엔드포인트:

1. `PATCH /api/v1/booths/me/waitings/call`
2. `PATCH /api/v1/waitings/{waitingId}/admit`
3. `DELETE /api/v1/waitings/{waitingId}/admin`

응답은 모두 기존 프로젝트 컨벤션에 맞게 `ResponseUtils`를 사용했다.

- 호출: `ResponseUtils.ok(response)`
- 입장: `ResponseUtils.ok(response)`
- 관리자 취소: `ResponseUtils.ok(null)`

### 3.5 `WaitingService` 핵심 구현

파일:

- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`

#### 1. `callNextWaiting(boothId)` 추가

핵심 로직은 아래 순서로 동작한다.

1. 부스 존재 여부 확인
2. 해당 부스의 `WAITING` 목록을 순번 오름차순 조회
3. 각 후보를 순회하며
4. 다른 부스에서 이미 `CALLED`, `REGISTERED`, `ENTERED` 상태인지 검사
5. 아니면 그 사람을 호출 대상으로 확정
6. `CALLED` 전이
7. `calledAt`, `callExpiresAt` 세팅
8. 응답 반환

이때 "다른 부스에서 이미 앞큐 상태인 방문자"를 건너뛰는 것이 프롬프트에서 강조한 Skip 로직이다.

구현에는 기존 repository 메서드를 그대로 활용했다.

- `findAllByBoothIdAndStatusInOrderByWaitingNumberAsc(...)`
- `existsByVisitorIdAndBoothIdNotAndStatusIn(...)`

즉, 이번 작업에서는 새 repository 메서드를 추가하지 않아도 요구사항 구현이 가능했다.

#### 2. `admitWaiting(waitingId, boothId)` 추가

입장 처리는 `REGISTERED` 상태만 허용하도록 구현했다.

처리 순서:

1. 대기 건 조회
2. 헤더의 `X-Booth-Id`와 대기 건의 `boothId` 일치 여부 검증
3. 상태가 `REGISTERED`인지 확인
4. `ENTERED`로 변경
5. `enteredAt` 기록

여기서 `REGISTERED` 검증은 바로 앞 단계인 QR 체크인 로직과 연결되는 핵심 지점이다.

즉, QR 도메인이 기대하는 `CALLED -> REGISTERED` 결과를 이번 API가 정확히 받아서 `ENTERED`로 이어 주는 구조다.

#### 3. `cancelWaitingByAdmin(waitingId, boothId)` 추가

관리자 취소는 아래 상태만 금지하도록 구현했다.

- `ENTERED`
- `EXITED`
- `CANCELED`

그 외 허용 상태에서는 `CANCELED`로 바꾸고 `exitedAt`을 기록한다.

여기서도 먼저 부스 소유권 검증을 통과해야 상태 전이가 가능하게 만들었다.

#### 4. 보조 메서드 추가

이번 작업에서 새로 쓴 내부 검증/계산 메서드는 아래와 같다.

- `validateWaitingBooth(...)`
- `resolveCallValidTimeSeconds(...)`

`resolveCallValidTimeSeconds(...)`는 `BoothPolicy.callValidTime`을 읽고, 값이 없거나 0 이하이면 `180초` 기본값을 사용하도록 구현했다. 이 기본값도 `QR` 도메인과 동일하다.

---

## 4. 테스트 보강 내역

파일:

- `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

이번 작업에서는 기존 Waiting 테스트 파일을 확장하여, 프롬프트가 요구한 크로스 도메인 시나리오를 명시적으로 검증했다.

### 4.1 호출 Skip 로직 테스트

추가 테스트:

- `callNextWaiting_success_skipsVisitorInFrontQueueAtOtherBooth()`

검증 내용:

- 1번 대기자는 현재 부스에서는 `WAITING`이지만
- 다른 부스에서 이미 `ENTERED`/앞큐 상태라고 가정
- 이 경우 1번은 건너뛰고 2번 대기자가 `CALLED` 되는지 확인

이 테스트가 이번 프롬프트의 핵심 요구사항을 직접 검증한다.

추가로 아래 예외 시나리오도 넣었다.

- `callNextWaiting_fail_whenCandidateNotFound()`

즉, 호출 가능한 후보가 없을 때 `CALL_CANDIDATE_NOT_FOUND`가 발생하는지도 확인했다.

### 4.2 QR 연동 상태 검증 테스트

추가 테스트:

- `admitWaiting_success_whenRegistered()`
- `admitWaiting_fail_whenStatusIsWaiting()`
- `admitWaiting_fail_whenStatusIsCalled()`

검증 내용:

- `WAITING` 상태는 입장 처리 불가
- `CALLED` 상태도 입장 처리 불가
- 오직 `REGISTERED`일 때만 `ENTERED`로 바뀜

즉, `QR 스캔 완료 후 상태`만 다음 단계로 받을 수 있게 명확히 고정했다.

### 4.3 관리자 취소 테스트

추가 테스트:

- `cancelWaitingByAdmin_success()`
- `cancelWaitingByAdmin_fail_whenInvalidStatus()`

검증 내용:

- `CALLED` 같은 유효 상태는 취소 가능
- `ENTERED` 상태는 취소 불가

### 4.4 기존 테스트 유지

기존 Waiting 1차, 2차 API 테스트도 계속 유지했다.

- 대기 생성
- 동일 부스 중복 대기 차단
- 활성 대기 수 초과 차단
- 일반 사용자 취소
- 미루기
- 일반 사용자 종료
- 내 대기 목록 조회
- 예상 대기 시간 조회

즉, 이번 작업은 3차 API를 추가하면서도 기존 흐름이 깨지지 않았는지 함께 검증하는 구조로 정리했다.

---

## 5. 검증 결과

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
2. 스타일 규칙을 만족하며
3. Waiting 단위 테스트뿐 아니라 전체 테스트 기준으로도 다른 도메인과 충돌하지 않는 상태

임을 확인했다.

---

## 6. 변경 파일 목록

### 수정 파일

- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`
- `src/main/java/com/freeline/domain/waiting/converter/WaitingConverter.java`
- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
- `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

### 추가 파일

- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingCallResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingAdmitResDto.java`

---

## 7. 최종 정리

이번 prompt26 작업으로 `Queue(Waiting)` 3차 관리자 API가 구현되었고, `QR` 도메인과의 상태 전이 파이프라인도 완성되었다.

1. 부스 관리자는 호출 가능한 다음 대기자를 선택해 `CALLED`로 전이시킬 수 있다.
2. 이때 다른 부스에서 이미 앞큐 상태인 방문자는 Skip 된다.
3. QR 도메인은 이 `CALLED` 상태를 받아 `REGISTERED`로 바꾼다.
4. 이번에 구현한 관리자 입장 API는 오직 `REGISTERED`만 받아 `ENTERED`로 바꾼다.
5. 관리자 취소 API는 허용 상태 범위 안에서 대기/노쇼를 `CANCELED` 처리할 수 있다.

특히 이번 구현의 핵심은 프롬프트의 문구를 기계적으로 따르지 않고, **실제 프로젝트 스키마와 QR 도메인의 구현을 기준으로 `callValidTime`을 초 단위로 맞춘 것**이다. 이 결정 덕분에 `Waiting`과 `QR` 사이의 호출 만료 시간 해석이 일치하게 되었고, 크로스 도메인 정합성이라는 이번 작업의 본래 목적을 충족할 수 있었다.
