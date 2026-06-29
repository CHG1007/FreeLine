# prompt16 수행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt16.md`의 요구사항에 따라 `Event` 도메인에 행사 운영 정책 업서트 API를 구현했다.

- 대상 API: `PUT /api/v1/events/{eventId}/policies`
- 임시 인증 방식: `X-Event-Admin-Id` 헤더 사용
- 핵심 동작:
  - 행사 주최자 권한 검증
  - 행사 정책이 없으면 신규 생성
  - 행사 정책이 있으면 기존 값 수정
  - 요청 본문 `snake_case` 매핑 지원
  - Bean Validation 적용
  - 단위 테스트 및 Checkstyle 검증 수행

이번 작업은 단순 DTO 추가가 아니라, 엔티티 관계, 서비스 업서트 로직, 컨트롤러 노출, 응답 DTO, 테스트 보강까지 한 번에 반영하는 형태로 진행했다.

---

## 2. 구현 결과 요약

이번 작업으로 아래 기능이 실제로 추가되었다.

- `EventPolicy` 엔티티 신설
- `Event` 와 `EventPolicy` 간 1:1 연관관계 추가
- 정책 저장소 `EventPolicyRepository` 추가
- 요청 DTO `EventPolicyReqDto` 추가
- 응답 DTO `EventPolicyResDto` 추가
- 변환기 `EventPolicyConverter` 추가
- `EventService.upsertEventPolicy(...)` 추가
- `EventController`에 `PUT /api/v1/events/{eventId}/policies` 엔드포인트 추가
- `EventServiceTest`에 정책 생성/수정/권한 실패/DTO Validation 테스트 추가

---

## 3. 세부 구현 내용

### 3.1 엔티티 설계

행사 운영 정책을 저장하기 위해 `EventPolicy` 엔티티를 새로 만들었다.

- 테이블명: `event_policies`
- 기본 키: `id`
- 연관관계:
  - `EventPolicy` -> `Event` : `@OneToOne`
  - `Event` -> `EventPolicy` : `mappedBy = "event"` 양방향 1:1
- 감사 필드:
  - `BaseEntity` 상속을 통해 `createdAt`, `updatedAt` 자동 관리

정책 필드는 모두 `Integer` 타입으로 구성했다.

- `defaultStaySec`
- `defaultMaxWaiting`
- `defaultCallCount`
- `defaultCallTtl`
- `defaultDeferLimit`

또한 수정 시 전체 정책 값을 덮어쓸 수 있도록 `updatePolicy(...)` 메서드를 추가했다.

이 구조로 인해 정책 리소스는 행사 하나에 정확히 하나만 연결되며, `PUT` 의미에 맞게 전체 기본 정책 세트를 교체하는 방식으로 동작한다.

### 3.2 DTO 및 JSON 매핑

요구사항에서 요청/응답 키를 `snake_case`로 명시했기 때문에 Jackson 매핑을 DTO 레벨에서 명시적으로 처리했다.

- `EventPolicyReqDto`
  - `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)` 적용
  - 요청 JSON 예:
    - `default_stay_sec`
    - `default_max_waiting`
    - `default_call_count`
    - `default_call_ttl`
    - `default_defer_limit`
- `EventPolicyResDto`
  - 응답 JSON도 동일하게 `snake_case`로 직렬화되도록 설정
  - 반환 필드:
    - `policy_id`
    - `event_id`
    - `updated_at`

시간 응답 형식은 기존 이벤트 응답 DTO 스타일에 맞춰 `yyyy-MM-dd HH:mm:ss`, `Asia/Seoul` 포맷을 유지했다.

### 3.3 Validation 반영

`EventPolicyReqDto`에는 명세에 맞는 Bean Validation을 추가했다.

- `defaultStaySec`
  - `@NotNull`
  - `@Positive`
  - 즉, 반드시 존재해야 하고 0보다 커야 한다.
- 나머지 4개 정수 필드
  - `@NotNull`
  - `@Min(0)`
  - 즉, 반드시 존재해야 하고 0 이상이어야 한다.

이 Validation은 컨트롤러의 `@Valid`와 연결되므로, 잘못된 입력은 기존 `GlobalExceptionHandler` 흐름을 통해 `INVALID_INPUT` 응답으로 처리된다.

### 3.4 서비스 로직

서비스 계층에는 `upsertEventPolicy(...)` 메서드를 추가했다.

처리 순서는 다음과 같다.

1. `getAuthorizedEvent(eventAdminId, eventId)` 로 행사 존재 여부와 주최자 권한을 먼저 검증한다.
2. `eventPolicyRepository.findByEvent_Id(eventId)` 로 해당 행사 정책 존재 여부를 조회한다.
3. 조회 결과에 따라 분기한다.
   - 정책이 있으면 `updatePolicy(...)` 호출
   - 정책이 없으면 새 `EventPolicy` 생성 후 `event.assignPolicy(...)` 로 연결
4. `eventPolicyRepository.saveAndFlush(...)` 로 저장한다.
5. `EventPolicyResDto` 로 변환해 반환한다.

즉, 이번 구현은 명세의 핵심 요구사항이었던 `PUT`의 업서트 성격을 그대로 반영한다.

### 3.5 컨트롤러 노출

`EventController`에 아래 엔드포인트를 추가했다.

```http
PUT /api/v1/events/{eventId}/policies
X-Event-Admin-Id: {adminId}
Content-Type: application/json
```

요청 본문은 `@Valid @RequestBody EventPolicyReqDto`로 받고, 서비스 결과는 기존 공통 응답 포맷인 `BaseResponse<EventPolicyResDto>`로 반환하도록 맞췄다.

---

## 4. 테스트 보강 내용

`EventServiceTest`에 아래 테스트를 추가했다.

### 4.1 정책 최초 생성 성공

정책이 없는 행사에 대해 `upsertEventPolicy(...)`를 호출했을 때:

- 정책이 새로 생성되는지
- 응답의 `policyId`, `eventId`, `updatedAt`이 정상인지
- `Event`와 `EventPolicy` 연결이 형성되는지

를 검증했다.

### 4.2 정책 수정 성공

이미 정책이 존재하는 행사에 대해 `upsertEventPolicy(...)`를 호출했을 때:

- 기존 정책 ID를 유지하는지
- 5개 정책 값이 새 요청 값으로 갱신되는지
- 수정 시각이 반환되는지

를 검증했다.

### 4.3 권한 없음 실패

다른 주최자가 소유한 행사에 대해 정책 업서트를 시도했을 때:

- `ACCESS_DENIED` 예외가 발생하는지
- 정책 저장소 조회/저장이 일어나지 않는지

를 검증했다.

### 4.4 DTO Validation 실패

`EventPolicyReqDto`에 아래와 같은 잘못된 값을 넣고 검증했다.

- `defaultStaySec = 0`
- 나머지 정수 필드 = `-1`

그 결과 5개 필드 모두 제약 위반으로 잡히는지 확인했다.  
이 테스트는 서비스 로직이 아니라 DTO 제약 자체를 확인하는 목적이다.

---

## 5. 실제 반영 파일

이번 작업에서 수정 또는 추가한 주요 파일은 아래와 같다.

- `src/main/java/com/freeline/domain/event/entity/Event.java`
- `src/main/java/com/freeline/domain/event/entity/EventPolicy.java`
- `src/main/java/com/freeline/domain/event/repository/EventPolicyRepository.java`
- `src/main/java/com/freeline/domain/event/dto/request/EventPolicyReqDto.java`
- `src/main/java/com/freeline/domain/event/dto/response/EventPolicyResDto.java`
- `src/main/java/com/freeline/domain/event/converter/EventPolicyConverter.java`
- `src/main/java/com/freeline/domain/event/service/EventService.java`
- `src/main/java/com/freeline/domain/event/controller/EventController.java`
- `src/test/java/com/freeline/domain/event/service/EventServiceTest.java`

---

## 6. 검증 수행 결과

아래 명령으로 테스트와 체크스타일을 실행했다.

```bash
./gradlew.bat test checkstyleMain checkstyleTest
```

실행 결과:

- `BUILD SUCCESSFUL`
- `test` 통과
- `checkstyleMain` 통과
- `checkstyleTest` 통과

즉, 이번 변경은 기능 구현뿐 아니라 코드 스타일 규칙까지 포함해 현재 프로젝트 기준으로 정상 검증되었다.

---

## 7. 구현 시 고려한 사항

### 7.1 ErrorCode 추가 여부

이번 기능은 별도의 신규 비즈니스 예외 코드가 필요하지 않았다.

- 행사 없음: 기존 `EVENT_NOT_FOUND`
- 권한 없음: 기존 `ACCESS_DENIED`
- 입력값 오류: 기존 `INVALID_INPUT` + `GlobalExceptionHandler`

따라서 불필요하게 `ErrorCode`를 늘리지 않고 기존 예외 체계를 재사용했다.

### 7.2 `PUT` 의미 유지

이번 API는 PATCH처럼 일부 필드만 수정하는 방식이 아니라, 정책 전체 세트를 업서트하는 방식으로 구현했다.  
즉 요청 본문에 들어온 5개 정책 값을 기준으로 현재 정책을 전부 갱신한다.

이 방식이 명세의 “설정 및 수정”과 `PUT`의 성격에 더 잘 맞는다.

### 7.3 기존 구조 재사용

권한 검증은 새 로직을 만들지 않고 기존 `getAuthorizedEvent(...)`를 그대로 활용했다.  
이로 인해 상세 조회, 행사 수정, 행사 삭제, 행사 정책 업서트가 모두 동일한 권한 판단 기준을 공유하게 되었다.

---

## 8. 최종 결론

`prompt16`의 요구사항에 따라 행사 운영 정책 업서트 API를 실제 코드에 반영했고, 요청/응답 스펙, `snake_case` 매핑, Validation, 주최자 권한 검증, 업서트 로직, 테스트 보강까지 모두 구현했다.

또한 `./gradlew.bat test checkstyleMain checkstyleTest` 실행 결과가 성공으로 확인되어, 현재 작업 결과는 기능과 스타일 규칙 양쪽 모두에서 유효한 상태다.
