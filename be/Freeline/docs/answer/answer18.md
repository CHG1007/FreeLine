# prompt18 수행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt18.md`의 요구사항에 따라 `Event` 도메인에 실시간 행사 운영 대시보드 조회 API를 구현했다.

이번 작업의 핵심 조건은 다음과 같았다.

- 엔드포인트: `GET /api/v1/events/{eventId}/dashboard`
- 헤더 기반 임시 인증: `X-Event-Admin-Id`
- `Booth`, `Waiting` 도메인이 아직 없으므로 실제 통계는 더미 데이터 하드코딩
- 서비스 레이어에서 권한 검증과 행사 상태(`OPEN`) 검증 수행
- 응답 JSON은 `snake_case`로 반환
- 실패 케이스를 포함한 `EventServiceTest` 보강

요구사항에 맞춰 컨트롤러, 서비스, DTO, 에러 코드, 테스트를 모두 반영했고, 마지막으로 테스트를 실제 실행해 성공 여부를 확인했다.

---

## 2. 구현 내용

## 2.1 컨트롤러 API 추가

`EventController`에 아래 엔드포인트를 추가했다.

- `GET /api/v1/events/{eventId}/dashboard`

처리 방식은 기존 Event API 패턴을 그대로 따랐다.

- `X-Event-Admin-Id` 헤더를 받아 서비스에 전달
- `eventId`는 `@PathVariable`로 전달
- 응답은 `ResponseUtils.ok(...)`를 사용해 `BaseResponse<EventDashboardResDto>` 형태로 반환

즉, 현재 프로젝트의 응답 포맷 규칙과 일관되게 연결했다.

---

## 2.2 응답 DTO 4종 추가

명세에서 요구한 4개의 DTO를 새로 추가했다.

- `EventDashboardResDto`
- `DashboardSummaryDto`
- `BoothCongestionDto`
- `TopWaitingBoothDto`

적용 사항은 다음과 같다.

- 모두 `record` + `@Builder` 구조로 작성
- `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)` 적용
- 명세의 JSON key가 `snake_case`로 직렬화되도록 구성

응답 구조는 아래 필드를 담도록 만들었다.

### `EventDashboardResDto`

- `eventId`
- `eventStatus`
- `summary`
- `boothCongestion`
- `topWaitingBooths`
- `lastUpdated`

### `DashboardSummaryDto`

- `totalWaitingTeams`
- `totalCompletedTeams`
- `averageWaitingTime`
- `activeBoothsCount`

### `BoothCongestionDto`

- `smooth`
- `normal`
- `congested`

### `TopWaitingBoothDto`

- `boothId`
- `name`
- `waitingTeams`
- `expectedWaitMin`

또한 `lastUpdated`는 명세 지시대로 `LocalDateTime.now()` 기반으로 채우도록 구현했다.

---

## 2.3 EventConverter 확장

기존 구조상 서비스에서 직접 DTO를 세부 조립하기보다는 `EventConverter`를 통해 응답 DTO를 만드는 방식이 더 자연스러웠다.  
그래서 `EventConverter`에 `toEventDashboardResDto(...)` 메서드를 추가해 아래 값을 조합하도록 만들었다.

- 행사 기본 정보
- 요약 통계 DTO
- 혼잡도 DTO
- 상위 대기 부스 목록
- 마지막 갱신 시각

이렇게 해두면 이후 더미 데이터가 실제 DB 조회 결과로 교체되더라도 서비스와 변환 책임이 비교적 깔끔하게 유지된다.

---

## 2.4 서비스 로직 추가

`EventService`에 `getEventDashboard(Long eventAdminId, Long eventId)` 메서드를 추가했다.

구현 흐름은 다음과 같다.

1. `getAuthorizedEvent(eventAdminId, eventId)`를 호출해 행사 존재 여부와 주최자 권한을 먼저 검증
2. 조회한 `Event`의 상태가 `OPEN`인지 확인
3. `OPEN`이 아니면 `EventException(ErrorCode.EVENT_NOT_OPEN_FOR_DASHBOARD)` 발생
4. 현재는 `Booth`, `Waiting` 도메인이 없으므로 더미 데이터를 하드코딩
5. `EventConverter.toEventDashboardResDto(...)`를 통해 응답 생성

이번 작업에서 사용한 더미 데이터는 명세 예시와 동일하게 맞췄다.

- 전체 대기 팀 수: `156`
- 전체 완료 팀 수: `430`
- 평균 대기 시간: `45`
- 운영 중인 부스 수: `12`
- 혼잡도 집계: `smooth=8`, `normal=3`, `congested=1`
- 상위 대기 부스:
  - `boothId=15`
  - `name="인기 굿즈존"`
  - `waitingTeams=45`
  - `expectedWaitMin=90`

또한 추후 실제 구현 지점을 명확히 하기 위해 TODO 주석도 남겼다.

- `Replace with actual DB queries after Booth and Waiting domains are implemented.`

---

## 2.5 에러 코드 추가

명세에서 요구한 신규 에러 코드를 `ErrorCode`에 추가했다.

- `EVENT_NOT_OPEN_FOR_DASHBOARD`
- HTTP Status: `400 Bad Request`
- 메시지: `진행 중(OPEN)인 행사만 대시보드를 조회할 수 있습니다.`

이 에러는 아래 상황에서 발생한다.

- 행사 자체는 존재함
- 요청한 관리자도 해당 행사 권한이 있음
- 하지만 행사 상태가 `OPEN`이 아님

즉, 권한 오류(`ACCESS_DENIED`)와 비즈니스 상태 오류를 구분해서 응답할 수 있게 됐다.

---

## 2.6 테스트 코드 보강

`EventServiceTest`에 대시보드 조회 관련 테스트 3개를 추가했다.

### 1. 대시보드 조회 성공

- `OPEN` 상태 행사에 대해 조회 성공
- 응답의 핵심 더미 데이터가 정확히 들어가는지 검증
- `topWaitingBooths` 첫 항목과 `lastUpdated` 값까지 확인

### 2. 권한 없음 실패

- 다른 관리자가 소유한 행사에 접근할 때 `ACCESS_DENIED`가 발생하는지 검증

### 3. 행사 상태가 OPEN이 아닐 때 실패

- `READY` 상태 행사에 대해 조회 시 `EVENT_NOT_OPEN_FOR_DASHBOARD`가 발생하는지 검증

이로써 성공/권한 실패/상태 실패의 핵심 시나리오가 모두 테스트로 보강됐다.

---

## 3. 변경 파일

이번 작업으로 직접 변경되거나 새로 추가된 주요 파일은 아래와 같다.

### 수정 파일

- `src/main/java/com/freeline/domain/event/controller/EventController.java`
- `src/main/java/com/freeline/domain/event/service/EventService.java`
- `src/main/java/com/freeline/domain/event/converter/EventConverter.java`
- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/test/java/com/freeline/domain/event/service/EventServiceTest.java`

### 신규 파일

- `src/main/java/com/freeline/domain/event/dto/response/EventDashboardResDto.java`
- `src/main/java/com/freeline/domain/event/dto/response/DashboardSummaryDto.java`
- `src/main/java/com/freeline/domain/event/dto/response/BoothCongestionDto.java`
- `src/main/java/com/freeline/domain/event/dto/response/TopWaitingBoothDto.java`

---

## 4. 실행 결과

구현 후 아래 테스트를 실제 실행했다.

```bash
./gradlew test --tests com.freeline.domain.event.service.EventServiceTest
```

실행 결과는 다음과 같다.

- `BUILD SUCCESSFUL`
- `EventServiceTest` 컴파일 및 테스트 통과

즉, 이번 작업 범위의 핵심 서비스 로직은 현재 기준에서 정상 동작함을 확인했다.

---

## 5. 최종 응답 구조 요약

현재 구현 기준으로 성공 시 응답은 아래 형태를 따른다.

```json
{
  "event_id": 102,
  "event_status": "OPEN",
  "summary": {
    "total_waiting_teams": 156,
    "total_completed_teams": 430,
    "average_waiting_time": 45,
    "active_booths_count": 12
  },
  "booth_congestion": {
    "smooth": 8,
    "normal": 3,
    "congested": 1
  },
  "top_waiting_booths": [
    {
      "booth_id": 15,
      "name": "인기 굿즈존",
      "waiting_teams": 45,
      "expected_wait_min": 90
    }
  ],
  "last_updated": "현재 서버 시각"
}
```

주의할 점은 `last_updated`만 매 요청 시점의 현재 시간으로 동적으로 생성되고, 나머지 통계 수치는 현재 단계에서는 더미 데이터라는 점이다.

---

## 6. 결론

prompt18의 요구사항은 다음 기준으로 모두 반영했다.

- 대시보드 조회 API 추가
- 권한 검증 적용
- `OPEN` 상태 검증 적용
- `snake_case` DTO 4종 추가
- 더미 통계 데이터 반환
- 신규 에러 코드 추가
- 서비스 테스트 3건 추가
- 실제 테스트 실행 후 성공 확인

따라서 이번 작업은 명세 수준에서 요구한 "실시간 행사 운영 대시보드 현황 조회" API의 1차 구현을 완료한 상태다.  
추후 `Booth` 및 `Waiting` 도메인이 도입되면, 현재 서비스 내부의 더미 데이터 부분만 실제 조회 로직으로 교체하면 된다.
