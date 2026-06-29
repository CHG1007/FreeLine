# prompt20 실행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt20.md`의 요구사항에 따라 `Queue(Waiting)` 1차 API 3종을 구현했다.

- `POST /api/v1/booths/{boothId}/waitings`
- `GET /api/v1/visitors/me/waitings`
- `GET /api/v1/booths/{boothId}/waitings/expected-time`

이번 작업은 기존 프로젝트 구조를 먼저 확인한 뒤 진행했다. 프롬프트에는 최소 `Booth` 엔티티와 `Waiting` 엔티티를 새로 만들라고 되어 있었지만, 현재 저장소에는 이미 `Booth`, `BoothWaiting`, `BoothPolicy`, `Visitor` 엔티티가 존재하고 `booth_waiting` 테이블 DDL도 준비되어 있었다. 따라서 중복 모델을 새로 만드는 대신 기존 도메인을 확장하는 방향으로 구현했다.

이 방식의 장점은 다음과 같다.

- 기존 `QR`, `BoothMap`, `Booth` 도메인과 동일한 `BoothWaiting` 상태 모델을 계속 사용할 수 있다.
- 이미 존재하는 `booth_waiting`, `booth_policies` 스키마를 그대로 활용할 수 있다.
- 이후 2차 대기열 기능(호출, 입장, 미루기 등) 구현 시 모델 충돌을 줄일 수 있다.

---

## 2. 구현 내용

### 2.1 새로 추가한 컴포넌트

대기열 전용 패키지를 새로 추가했다.

- `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`
- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
- `src/main/java/com/freeline/domain/waiting/converter/WaitingConverter.java`
- `src/main/java/com/freeline/domain/waiting/exception/WaitingException.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingCreateResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/VisitorWaitingResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/VisitorWaitingListResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingExpectedTimeResDto.java`

응답 DTO는 모두 `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)`를 적용해서 명세의 `snake_case` 응답 형식을 그대로 따르도록 했다.

### 2.2 기존 코드 확장

기존 부스/대기 관련 코드도 다음과 같이 확장했다.

- `ErrorCode`에 `MAX_WAITING_EXCEEDED` 추가
- `WaitingStatus`의 취소 상태 철자를 명세에 맞춰 `CANCELED`로 정리
- `BoothWaiting`에 `Booth` 연관관계 추가
- `BoothWaitingRepository`에 순번 계산, 활성 대기 수 계산, 방문자별 활성 대기 목록 조회, 다음 대기번호 계산용 메서드 추가
- `VisitorQueueStatus` enum 추가

`BoothWaiting`에 `Booth` 연관관계를 붙인 이유는 `GET /api/v1/visitors/me/waitings` 응답에서 `booth_name`이 필요하기 때문이다. 기존에는 `booth_id`만 있었기 때문에 응답 조립이 불편했는데, 이번에 읽기 전용 연관관계를 추가해서 해결했다.

---

## 3. API별 구현 상세

### 3.1 대기 등록 API

구현 메서드:

- `WaitingService#createWaiting`

적용한 핵심 로직:

1. `boothId`로 부스 존재 여부 확인
2. 방문자의 활성 대기 수 조회
3. 활성 대기 수가 3건 이상이면 `MAX_WAITING_EXCEEDED(403)` 예외 발생
4. 해당 부스의 가장 큰 `waiting_number`를 조회해서 다음 번호를 발급
5. `WAITING` 상태로 저장
6. 저장 후 현재 순번과 `visitor_queue_status`를 계산해서 응답

활성 대기 판정 기준은 프롬프트 명세대로 아래 4개 상태로 잡았다.

- `WAITING`
- `CALLED`
- `REGISTERED`
- `ENTERED`

### 3.2 내 대기 목록 조회 API

구현 메서드:

- `WaitingService#getMyWaitings`

반환 대상은 방문자의 활성 대기 목록이다.

응답 구성 방식:

- `visitor_queue_status`
  - `ENTERED`가 하나라도 있으면 `IN_BOOTH`
  - 없고 `CALLED` 또는 `REGISTERED`가 하나라도 있으면 `FRONT_QUEUE_OCCUPIED`
  - 그 외에는 `FREE`
- `waitings`
  - `waiting_id`
  - `booth_name`
  - `status`
  - `my_rank`
  - `postpone_available`

추가 판단 사항:

- `my_rank`는 현재 `WAITING` 상태일 때만 의미가 있으므로, 그 외 상태는 `0`으로 반환했다.
- `postpone_available`은 실제 미루기 API가 아직 없기 때문에, 현재 상태가 `CALLED`이고 `defer_count < booth_policy.defer_limit`일 때만 `true`가 되도록 단순 규칙으로 구현했다.
- `booth_policy`가 없으면 `postpone_available`은 `false`가 되도록 기본값을 `0`으로 두었다.

### 3.3 특정 부스 예상 시간 조회 API

구현 메서드:

- `WaitingService#getExpectedWaitingTime`

적용한 계산 로직:

- `current_rank`: 해당 부스의 `WAITING` 상태 건수
- `stay_time`: `booth_policies.stay_time`
- `avg_stay_time`: `stay_time`을 분 단위로 올림 변환한 값
- `estimated_minutes`: `current_rank * stay_time`을 분 단위로 올림 변환한 값

여기서 중요한 점은 현재 프로젝트 스키마의 `stay_time`이 초 단위 정수로 설계되어 있다는 점이다. 실제 `event_policies.expected_stay_time` 기본값도 `600`으로 들어가 있어 초 단위로 보는 것이 자연스럽다. 그래서 사용자 응답에서는 분 단위가 더 적절하다고 판단하여 `avg_stay_time`, `estimated_minutes` 모두 분 단위 값으로 맞췄다.

부스가 없을 때는 기존 `BOOTH_NOT_FOUND(404)`를 그대로 사용했다.

---

## 4. 테스트 보강 내용

프롬프트 지시에 맞춰 컨트롤러가 아니라 서비스 레이어 테스트를 추가했다.

추가 파일:

- `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

추가한 테스트 시나리오:

1. 대기 등록 성공
2. 활성 대기 3건 초과 시 `WaitingException(MAX_WAITING_EXCEEDED)` 발생
3. 내 대기 목록 조회 성공
4. 예상 대기 시간 조회 성공
5. 존재하지 않는 부스 예상 시간 조회 실패

특히 프롬프트에서 강조한 “활성 대기 3개 초과 시 예외 발생 여부”는 별도 테스트로 직접 검증했다.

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
- 체크스타일 통과
- 전체 테스트 통과

즉, 이번 변경으로 인해 기존 `booth`, `boothmap`, `event`, `qr`, `goods` 테스트에는 회귀가 발생하지 않았다.

---

## 6. 최종 변경 파일 목록

### 신규 파일

- `src/main/java/com/freeline/domain/booth/entity/VisitorQueueStatus.java`
- `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`
- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
- `src/main/java/com/freeline/domain/waiting/converter/WaitingConverter.java`
- `src/main/java/com/freeline/domain/waiting/exception/WaitingException.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingCreateResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/VisitorWaitingResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/VisitorWaitingListResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingExpectedTimeResDto.java`
- `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

### 수정 파일

- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/main/java/com/freeline/domain/booth/entity/BoothWaiting.java`
- `src/main/java/com/freeline/domain/booth/entity/WaitingStatus.java`
- `src/main/java/com/freeline/domain/booth/repository/BoothWaitingRepository.java`

---

## 7. 남긴 가정과 후속 고려사항

이번 구현은 프롬프트 범위 내에서 동작 가능한 1차 버전으로 정리했다. 다만 아래 항목은 후속 기능에서 더 구체화할 필요가 있다.

1. `visitor` 실존 검증
현재는 `X-Visitor-Id`를 그대로 사용한다. 실제 운영 전에는 `visitors` 테이블 존재 여부 검증 또는 인증 연동이 필요하다.

2. 동일 방문자의 동일 부스 중복 대기 방지
프롬프트에는 명시되지 않아 이번에는 막지 않았다. 정책이 정해지면 repository 조건을 추가해야 한다.

3. `my_rank` 표현 방식
현재는 `WAITING` 상태가 아닐 경우 `0`을 반환한다. 프론트 요구에 따라 `null` 허용 DTO로 바꾸는 편이 더 나을 수도 있다.

4. 예상 시간 계산 기준
현재는 `booth_policy.stay_time`을 초 단위로 보고 분으로 환산했다. 만약 팀 내에서 단위를 분으로 사용하기로 정하면 계산식을 다시 맞춰야 한다.

5. `postpone_available` 정책
지금은 `CALLED` 상태와 `defer_limit`만 반영한 단순 규칙이다. 추후 실제 미루기 API와 함께 호출 가능 시간, 최대 횟수, 프론트 큐 상태를 함께 반영해야 한다.

---

## 8. 결론

`prompt20`의 요구사항 범위인 대기 등록, 내 대기 목록 조회, 특정 부스 예상 시간 조회 API를 모두 구현했고, 명세상 핵심 제약인 “활성 대기 3건 초과 금지”를 서비스 레이어 테스트로 검증했다. 또한 기존 코드베이스에 이미 존재하던 `Booth`, `BoothWaiting`, `BoothPolicy` 구조를 재사용하여 중복 모델 생성을 피했고, 전체 테스트 및 체크스타일까지 통과한 상태로 마무리했다.
