# prompt19 수행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt19.md`의 요구사항에 따라 현재 워크트리의 변경 사항을 분석하고, `docs/` 하위 파일을 완전히 제외한 상태에서 논리적인 커밋 단위와 MR 본문 초안을 정리했다.

이번 분석의 기준은 다음과 같다.

- `docs/` 하위 파일은 개인 기록이므로 커밋 목록과 MR 설명에서 완전히 제외
- 커밋 제목은 Conventional Commits 규약 준수
- 현재 구현의 중심은 `Event` 도메인 대시보드 조회 API
- 기능 구현 코드와 검증용 테스트 코드는 가능한 한 분리
- 대시보드 작업과 무관한 변경은 본 기능 커밋에서 제외

현재 확인된 작업 브랜치는 아래와 같다.

- `be/S14P21A207-99`

---

## 2. 현재 변경 사항 분석

`docs/`를 제외한 현재 워크트리 변경은 아래처럼 나뉜다.

### 2.1 대시보드 API와 직접 관련된 변경

- `src/main/java/com/freeline/domain/event/controller/EventController.java`
- `src/main/java/com/freeline/domain/event/service/EventService.java`
- `src/main/java/com/freeline/domain/event/converter/EventConverter.java`
- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/main/java/com/freeline/domain/event/dto/response/EventDashboardResDto.java`
- `src/main/java/com/freeline/domain/event/dto/response/DashboardSummaryDto.java`
- `src/main/java/com/freeline/domain/event/dto/response/BoothCongestionDto.java`
- `src/main/java/com/freeline/domain/event/dto/response/TopWaitingBoothDto.java`

이 파일들은 하나의 기능 흐름으로 강하게 연결된다.

- 대시보드 응답 DTO 정의
- `snake_case` 응답 직렬화
- 컨트롤러 엔드포인트 추가
- 서비스 레이어 권한 및 `OPEN` 상태 검증
- 더미 통계 데이터 반환
- 대시보드 전용 에러 코드 추가
- 변환 로직 추가

즉, 이 범위는 하나의 `feat` 커밋으로 묶는 것이 가장 자연스럽다.

### 2.2 테스트 보강

- `src/test/java/com/freeline/domain/event/service/EventServiceTest.java`

이 파일의 변경은 기능 자체를 추가하는 것이 아니라 아래 내용을 검증하는 목적이 명확하다.

- 대시보드 조회 성공
- 권한 없음 실패
- `OPEN` 상태가 아닐 때 실패

따라서 테스트는 별도의 `test` 커밋으로 분리하는 편이 의도 전달이 더 명확하다.

### 2.3 이번 기능 커밋에서 제외해야 할 변경

현재 워크트리에는 아래 변경도 존재한다.

- 루트 `.gitignore`
- `be/Freeline/.gitignore`
- `fe/sample_app/package-lock.json`
- `docs/` 하위 전체

이 파일들은 이번 `Event` 대시보드 API 기능과 직접 연결되지 않는다.

특히 프롬프트 제약상 `docs/`는 반드시 제외해야 하고, `.gitignore` 및 프론트엔드 `package-lock.json`은 백엔드 대시보드 API 구현과 무관하므로 이번 커밋 목록과 MR 설명에서 빼는 것이 맞다.

---

## 3. 권장 커밋 구성

## 1. 커밋 목록 및 포함 파일

### [feat] feat: 실시간 행사 운영 대시보드 조회 API 구현

- **커밋 메시지 본문:**
  - add event dashboard response DTOs with snake_case mapping
  - implement GET /api/v1/events/{eventId}/dashboard endpoint
  - validate event admin ownership and OPEN status before dashboard lookup
  - return mock dashboard metrics until Booth and Waiting domains are implemented
  - add dedicated error code for non-open event dashboard access

- **포함할 파일 목록:**
  - `src/main/java/com/freeline/domain/event/controller/EventController.java`
  - `src/main/java/com/freeline/domain/event/service/EventService.java`
  - `src/main/java/com/freeline/domain/event/converter/EventConverter.java`
  - `src/main/java/com/freeline/common/error/ErrorCode.java`
  - `src/main/java/com/freeline/domain/event/dto/response/EventDashboardResDto.java`
  - `src/main/java/com/freeline/domain/event/dto/response/DashboardSummaryDto.java`
  - `src/main/java/com/freeline/domain/event/dto/response/BoothCongestionDto.java`
  - `src/main/java/com/freeline/domain/event/dto/response/TopWaitingBoothDto.java`

### [test] test: 행사 대시보드 조회 서비스 테스트 추가

- **커밋 메시지 본문:**
  - cover successful event dashboard lookup with mock metrics
  - verify access denied handling for unauthorized event admins
  - verify dashboard lookup failure when event status is not OPEN

- **포함할 파일 목록:**
  - `src/test/java/com/freeline/domain/event/service/EventServiceTest.java`

---

## 4. 커밋 분리 근거

### 4.1 왜 `feat`와 `test` 두 커밋으로 나누는가

이번 변경은 성격상 아래 두 층으로 분리된다.

- 실제 제품 기능을 추가하는 코드
- 그 기능의 동작과 예외를 검증하는 테스트 코드

이를 한 커밋으로 합칠 수도 있지만, 이번 경우는 테스트 목적이 매우 분명하므로 분리하는 편이 더 낫다.

- 리뷰어가 기능 구현과 검증 로직을 순서대로 읽을 수 있다.
- 커밋 메시지의 의미가 더 선명해진다.
- 추후 `git bisect`나 `cherry-pick` 시 의도 파악이 쉽다.

### 4.2 왜 기능 구현 파일들은 다시 더 쪼개지 않는가

DTO, 컨트롤러, 서비스, 컨버터, 에러 코드는 모두 이번 API를 완성하기 위한 수직 슬라이스에 가깝다.

- DTO 없이는 응답 스펙 구현이 불가능
- 컨트롤러 없이는 API가 노출되지 않음
- 서비스 없이는 권한/상태 검증과 더미 응답 조립이 불가능
- 에러 코드 없이는 명세된 실패 응답을 표현할 수 없음
- 컨버터 없이는 현재 코드 구조의 응답 조립 패턴과 어긋남

즉, 이들은 하나의 `feat` 커밋으로 묶는 것이 가장 읽기 좋다.

### 4.3 왜 `.gitignore`, `package-lock.json`, `docs/`는 제외하는가

이 파일들을 이번 기능 커밋에 섞으면 아래 문제가 생긴다.

- 커밋 제목과 실제 내용의 초점이 흐려진다.
- 리뷰어가 불필요한 변경까지 함께 검토해야 한다.
- 백엔드 `Event` 대시보드 API 변경과 무관한 파일이 MR 설명에 섞인다.

따라서 이번 기능 범위에서는 아래처럼 처리하는 것이 가장 적절하다.

- `docs/` 하위: 완전 제외
- `.gitignore`, `fe/sample_app/package-lock.json`: 별도 맥락이 있을 때 따로 커밋하거나, 의도된 변경이 아니라면 제외

---

## 5. MR (Merge Request) 본문

```markdown
## 관련 이슈
- 작업 브랜치: `be/S14P21A207-99`
- Jira 티켓: `S14P21A207-99`

## 설명
* feat: 실시간 행사 운영 대시보드 조회 API 추가
  - `GET /api/v1/events/{eventId}/dashboard` 엔드포인트를 추가하고, 행사 주최자 권한 및 `OPEN` 상태를 검증하도록 구현했습니다.
  - 대시보드 응답용 DTO 4종을 추가하고 `snake_case` 직렬화를 적용해 명세와 동일한 응답 구조를 반환하도록 구성했습니다.
  - 현재 `Booth`, `Waiting` 도메인이 없으므로 요약 통계와 혼잡도는 더미 데이터로 반환하며, 추후 실제 조회 로직으로 교체할 수 있도록 TODO를 남겼습니다.

* test: 대시보드 조회 서비스 테스트 추가
  - 대시보드 조회 성공, 권한 없음, `OPEN` 상태 아님 실패 시나리오를 단위 테스트로 보강했습니다.
```

---

## 6. 최종 정리

현재 워크트리 기준에서 `docs/`를 제외하고 이번 대시보드 기능과 직접 연결되는 변경은 다음 두 커밋으로 정리하는 구성이 가장 적절하다.

1. `feat: 실시간 행사 운영 대시보드 조회 API 구현`
2. `test: 행사 대시보드 조회 서비스 테스트 추가`

이 구성이 적절한 이유는 다음과 같다.

- 기능 추가와 테스트 보강의 책임이 명확히 분리된다.
- 리뷰어가 변경 의도를 빠르게 이해할 수 있다.
- MR 설명을 비즈니스 기능 중심으로 짧고 선명하게 유지할 수 있다.
- 프롬프트 제약인 `docs/` 완전 제외도 충족한다.

추가로 현재 워크트리에 존재하는 `.gitignore` 및 `fe/sample_app/package-lock.json` 변경은 이번 백엔드 API 작업 범위에서 제외하는 것이 타당하다.  
따라서 실제 커밋 전에는 대시보드 기능 관련 파일만 선택적으로 스테이징하는 방식이 가장 안전하다.
