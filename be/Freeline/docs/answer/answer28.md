# prompt28 실행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt28.md` 요구사항에 따라 `Queue(Waiting)` 그룹 4 기능인 **실시간 부스 대기열 현황 조회 API**를 구현했다.

이번 작업의 핵심 목표는 단순 조회 API 추가가 아니라, 대시보드 용도로 자주 호출될 가능성이 높은 조회를 **N+1 없이 한 번의 쿼리로 처리**하도록 만드는 것이었다.

구현한 API는 아래와 같다.

- `GET /api/v1/booths/me/queue`
- 헤더: `X-Booth-Id`

반환 데이터는

- `booth_id`
- `total_waiting_count`
- `queue_list`

구조를 따르며, `queue_list` 안에는 `visitor_name`까지 포함되므로 `Visitor` 연관 엔티티 조회를 반드시 같이 해결해야 했다.

---

## 2. 핵심 설계 판단

### 2.1 왜 fetch join이 필요한가

`queue_list` 항목에는 아래 필드가 필요하다.

- `waiting_id`
- `waiting_number`
- `visitor_name`
- `status`
- `defer_count`
- `called_at`

이 중 `visitor_name`은 `BoothWaiting` 단일 테이블만으로는 만들 수 없고, `Visitor` 엔티티를 참조해야 한다.

만약 단순히 `findAllByBoothIdAndStatusInOrderByWaitingNumberAsc(...)`로 `BoothWaiting` 목록만 가져온 뒤, 각 항목마다 `waiting.getVisitor().getName()`을 호출하면 LAZY 로딩으로 인해 건수만큼 추가 쿼리가 발생할 수 있다. 이것이 프롬프트가 지적한 N+1 문제다.

그래서 이번에는 repository 단계에서 아예 `JOIN FETCH w.visitor`를 사용해, 대기열 목록과 방문자 정보를 **한 번에 가져오는 전용 메서드**를 추가했다.

### 2.2 `total_waiting_count`를 별도 count 쿼리로 계산하지 않은 이유

프롬프트 명세는 `total_waiting_count`가 "조회된 `queue_list`의 총 크기와 동일"해야 한다고 명시했다.

따라서 이번 구현에서는 count 쿼리를 별도로 한 번 더 날리지 않고, fetch join 결과 리스트를 그대로 DTO로 변환한 뒤 `queueList.size()`를 사용했다.

이 방식의 장점은 아래와 같다.

1. 쿼리 수를 늘리지 않는다.
2. 필터링 기준과 count 기준이 어긋날 가능성이 없다.
3. 프롬프트 요구사항과 정확히 일치한다.

---

## 3. 코드 수정 내용

### 3.1 `BoothWaitingRepository` 최적화

파일:

- `src/main/java/com/freeline/domain/booth/repository/BoothWaitingRepository.java`

추가한 메서드:

```java
@Query("""
        select w
        from BoothWaiting w
        join fetch w.visitor
        where w.boothId = :boothId
          and w.status in :statuses
        order by w.waitingNumber asc
        """)
List<BoothWaiting> findWithVisitorByBoothIdAndStatusInOrderByWaitingNumberAsc(
        Long boothId,
        Collection<WaitingStatus> statuses
);
```

핵심 포인트:

- `join fetch w.visitor` 사용
- 활성 상태 조건을 `status in :statuses`로 받음
- 정렬을 `waitingNumber asc`로 고정

즉, 대시보드 조회는 이제 `BoothWaiting + Visitor`를 한 번에 가져오며, 서비스/컨버터에서 추가 쿼리를 유발하지 않는다.

### 3.2 대시보드 응답 DTO 추가

새 파일:

- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingDashboardResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingQueueItemDto.java`

구조:

`WaitingDashboardResDto`

- `booth_id`
- `total_waiting_count`
- `queue_list`

`WaitingQueueItemDto`

- `waiting_id`
- `waiting_number`
- `visitor_name`
- `status`
- `defer_count`
- `called_at`

두 DTO 모두 Waiting 도메인 기존 스타일에 맞춰 `record + @Builder + @JsonNaming(SnakeCase)` 조합으로 생성했다.

### 3.3 `WaitingConverter` 확장

파일:

- `src/main/java/com/freeline/domain/waiting/converter/WaitingConverter.java`

추가한 메서드:

- `toWaitingQueueItemDto(...)`
- `toWaitingDashboardResDto(...)`

매핑 방식은 아래와 같다.

- `visitorName`: `waiting.getVisitor().getName()`
- `status`: enum name 문자열
- `deferCount`: 그대로 반환
- `calledAt`: 상태에 따라 `null` 가능

즉, 컨버터가 대시보드 응답 조립 책임을 맡고, 서비스는 조회와 흐름 제어만 담당하도록 기존 구조를 유지했다.

### 3.4 `WaitingService` 조회 메서드 추가

파일:

- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`

추가한 메서드:

- `getBoothQueueDashboard(Long boothId)`

처리 순서:

1. `boothId` 유효성 확인
2. 활성 상태 목록(`WAITING`, `CALLED`, `REGISTERED`, `ENTERED`)을 기준으로 fetch join repository 메서드 호출
3. `WaitingQueueItemDto` 리스트로 변환
4. `queueList.size()` 기반 `totalWaitingCount` 생성
5. 최종 `WaitingDashboardResDto` 반환

여기서 활성 상태 목록은 기존 `ACTIVE_WAITING_STATUSES` 상수를 재사용했다. 즉, 그룹 1~3에서 이미 정의한 "활성 대기" 기준을 대시보드 조회에도 그대로 적용한 셈이다.

### 3.5 `WaitingController` 엔드포인트 추가

파일:

- `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`

추가한 엔드포인트:

```java
GET /api/v1/booths/me/queue
```

헤더:

- `X-Booth-Id`

응답은 기존 프로젝트 패턴과 동일하게 `ResponseUtils.ok(response)`를 사용했다.

즉, 관리자 호출 API와 같은 인증 방식, Waiting 도메인의 같은 컨트롤러, 같은 응답 래퍼 패턴을 유지했다.

---

## 4. 테스트 보강 내용

파일:

- `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

추가한 핵심 테스트:

- `getBoothQueueDashboard_success_returnsActiveWaitingsInOrder()`

이 테스트에서 검증한 내용은 아래와 같다.

1. 대기열 응답의 `boothId`가 맞는지
2. `totalWaitingCount`가 `queueList.size()`와 같은지
3. 응답 순서가 `waitingNumber` 기준 오름차순인지
4. `visitorName`, `deferCount`, `calledAt` 같은 세부 필드가 정상 매핑되는지
5. 서비스가 실제로 새 fetch join repository 메서드를 호출하는지

테스트에서는 `Visitor` 엔티티를 포함한 `BoothWaiting` 객체를 만들어, 대시보드 응답에 방문자 이름이 정상적으로 담기는지까지 검증했다.

이로써 프롬프트가 요구한 "활성 대기자만 조회되는지"와 "정렬 순서가 맞는지"를 서비스 단위 테스트 수준에서 확인할 수 있게 되었다.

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
3. Waiting 도메인 테스트뿐 아니라 전체 테스트 기준으로도 기존 기능과 충돌하지 않는 상태

임을 확인했다.

---

## 6. 변경 파일 목록

### 수정 파일

- `src/main/java/com/freeline/domain/booth/repository/BoothWaitingRepository.java`
- `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`
- `src/main/java/com/freeline/domain/waiting/converter/WaitingConverter.java`
- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
- `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

### 추가 파일

- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingDashboardResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingQueueItemDto.java`

---

## 7. 최종 정리

이번 prompt28 작업으로 `Queue(Waiting)` 그룹 4 기능인 **실시간 부스 대기열 현황 조회 API**가 구현되었다.

1. 부스 관리자는 `X-Booth-Id` 기반으로 현재 부스의 활성 대기열 전체를 조회할 수 있다.
2. 조회 대상 상태는 `WAITING`, `CALLED`, `REGISTERED`, `ENTERED`로 한정된다.
3. 정렬은 `waitingNumber` 오름차순으로 유지된다.
4. `visitor_name`까지 포함한 대시보드 응답을 제공한다.
5. 이 모든 조회가 `JOIN FETCH w.visitor` 기반 **한 방 쿼리**로 수행되어 N+1 문제를 방지한다.

즉, 이번 작업은 기능적으로는 관리자 대시보드 조회를 완성했고, 성능적으로는 대시보드성 API에서 가장 흔한 실수인 연관 엔티티 N+1 문제를 repository 단계에서 차단했다는 점에 의미가 있다. 그룹 1~4까지 이어진 Waiting 도메인의 사용자/관리자 흐름을 마무리하는 조회 API로서, 현재 구조 기준 충분히 실사용 가능한 수준으로 정리되었다.
