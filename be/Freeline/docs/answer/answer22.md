# prompt22 실행 결과 보고서

## 1. 작업 개요

`docs/prompt/prompt22.md`의 지시에 따라 현재 워킹트리의 변경 사항을 분석하고, `docs/` 하위 파일을 완전히 제외한 상태에서 논리적인 커밋 단위와 MR 본문 초안을 정리했다.

이번 분석 대상은 크게 두 묶음이다.

1. `Queue(Waiting)` 1차 그룹 API 신규 구현
2. 구현 직후 반영된 비즈니스 정책 고도화
   - 동일 부스 중복 대기 차단
   - 앞큐 포함 실제 `my_rank` 계산

또한 현재 워킹트리에는 백엔드 작업과 무관한 아래 변경도 존재한다.

- 루트 `.gitignore`
- 현재 디렉터리 `.gitignore`
- `docs/` 하위 파일 전부

프롬프트 제약에 따라 위 항목들은 모두 커밋 목록과 MR 설명에서 제외해야 한다.

---

## 2. 현재 변경 사항 분석

### 2.1 실제 백엔드 변경 파일

`docs/` 제외, 백엔드 소스 기준 변경 파일은 아래와 같다.

#### 수정 파일

- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/main/java/com/freeline/domain/booth/entity/BoothWaiting.java`
- `src/main/java/com/freeline/domain/booth/entity/WaitingStatus.java`
- `src/main/java/com/freeline/domain/booth/repository/BoothWaitingRepository.java`

#### 신규 파일

- `src/main/java/com/freeline/domain/booth/entity/VisitorQueueStatus.java`
- `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`
- `src/main/java/com/freeline/domain/waiting/converter/WaitingConverter.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingCreateResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/VisitorWaitingResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/VisitorWaitingListResDto.java`
- `src/main/java/com/freeline/domain/waiting/dto/response/WaitingExpectedTimeResDto.java`
- `src/main/java/com/freeline/domain/waiting/exception/WaitingException.java`
- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
- `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

### 2.2 변경 성격별 분류

이번 변경은 기술적으로는 하나의 기능 흐름이지만, Git 히스토리 관점에서는 아래 세 층으로 분리하는 것이 가장 읽기 좋다.

1. `feat`
   - 대기 등록 / 내 대기 목록 / 예상 시간 조회 API 자체를 추가한 층
2. `refactor`
   - 정책 변경 2가지를 반영한 로직 정교화 층
3. `test`
   - 서비스 레이어 검증을 추가/보강한 층

다만 아래 파일은 기능 추가와 정책 고도화가 같은 파일 안에 함께 들어 있으므로, 커밋을 깔끔하게 나누려면 `부분 스테이징`이 필요하다.

- `src/main/java/com/freeline/common/error/ErrorCode.java`
- `src/main/java/com/freeline/domain/booth/repository/BoothWaitingRepository.java`
- `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`
- `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

즉, “파일 단위 커밋”보다는 “hunk 단위 커밋”으로 가져가는 것이 가장 자연스럽다.

---

## 3. 권장 커밋 구성

## 1. 커밋 목록 및 포함 파일

### [feat] feat: 대기열 그룹 1 API 구현
- **커밋 메시지 본문:**
  - add waiting controller and service for queue group 1 APIs
  - implement waiting registration, my waiting list, and expected time lookup
  - add waiting response DTOs with snake_case mapping
  - reuse booth waiting and booth policy entities for queue domain
- **포함할 파일 목록:**
  - `src/main/java/com/freeline/domain/booth/entity/VisitorQueueStatus.java`
  - `src/main/java/com/freeline/domain/booth/entity/BoothWaiting.java`
  - `src/main/java/com/freeline/domain/booth/entity/WaitingStatus.java`
  - `src/main/java/com/freeline/domain/booth/repository/BoothWaitingRepository.java`  
    `feat`에 해당하는 기본 조회/카운트/번호 발급용 메서드만 부분 스테이징
  - `src/main/java/com/freeline/common/error/ErrorCode.java`  
    `MAX_WAITING_EXCEEDED` 추가분만 부분 스테이징
  - `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`
  - `src/main/java/com/freeline/domain/waiting/converter/WaitingConverter.java`
  - `src/main/java/com/freeline/domain/waiting/dto/response/WaitingCreateResDto.java`
  - `src/main/java/com/freeline/domain/waiting/dto/response/VisitorWaitingResDto.java`
  - `src/main/java/com/freeline/domain/waiting/dto/response/VisitorWaitingListResDto.java`
  - `src/main/java/com/freeline/domain/waiting/dto/response/WaitingExpectedTimeResDto.java`
  - `src/main/java/com/freeline/domain/waiting/exception/WaitingException.java`
  - `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`  
    최초 1차 API 구현분만 부분 스테이징

### [refactor] refactor: 동일 부스 중복 대기 차단 및 실제 순번 계산 로직 반영
- **커밋 메시지 본문:**
  - reject duplicate active waiting requests for the same booth
  - add a dedicated conflict error for duplicate booth waiting
  - compute my_rank from active ranked statuses instead of waiting-only status
  - refine waiting repository queries for policy-based rank calculation
- **포함할 파일 목록:**
  - `src/main/java/com/freeline/common/error/ErrorCode.java`  
    `ALREADY_WAITING_FOR_BOOTH` 추가분만 부분 스테이징
  - `src/main/java/com/freeline/domain/booth/repository/BoothWaitingRepository.java`  
    `existsByVisitorIdAndBoothIdAndStatusIn(...)` 및 `countByBoothIdAndStatusInAndWaitingNumberLessThan(...)` 추가분만 부분 스테이징
  - `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`  
    동일 부스 중복 검증, `RANKED_WAITING_STATUSES`, 정밀 `my_rank` 계산 로직만 부분 스테이징

### [test] test: 대기열 서비스 정책 리그레션 테스트 추가
- **커밋 메시지 본문:**
  - cover waiting registration success and active waiting limit validation
  - verify duplicate booth waiting is rejected with conflict error
  - verify front-queue users keep their actual my_rank
  - cover expected waiting time lookup scenarios
- **포함할 파일 목록:**
  - `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

---

## 4. 커밋 분리 근거

### 4.1 왜 `feat`와 `refactor`를 분리하는가

이번 작업은 시간 순서상 다음과 같이 진행됐다.

1. 먼저 1차 API 자체를 구현
2. 이후 기획 변경으로 정책을 고도화

이 흐름을 그대로 Git 히스토리에 남기면 리뷰어가 “무엇을 처음 만들었고”, “그 위에 어떤 정책을 추가로 얹었는지”를 훨씬 쉽게 따라갈 수 있다.

만약 이 둘을 한 커밋으로 합치면 아래 문제가 생긴다.

- 신규 API 구현 범위와 정책 보정 범위가 한 번에 섞인다.
- 리뷰어가 코드 의도를 시간 순서대로 읽기 어렵다.
- 추후 특정 정책 변경만 `cherry-pick`하거나 `bisect`하기가 불편해진다.

### 4.2 왜 `WaitingServiceTest`는 별도 `test` 커밋이 좋은가

`WaitingServiceTest`는 기능 구현 코드가 아니라 행위 검증 코드다. 별도 `test` 커밋으로 두면 다음 장점이 있다.

- 구현 코드와 검증 코드의 책임이 분리된다.
- 리뷰어가 기능 diff를 먼저 읽고, 이어서 테스트 diff를 읽을 수 있다.
- 히스토리상 “이 정책을 어떤 테스트로 보장하는지”가 더 명확해진다.

### 4.3 왜 일부 파일은 부분 스테이징이 필요한가

현재 `WaitingService`, `BoothWaitingRepository`, `ErrorCode`는 기능 추가와 정책 고도화가 한 파일 안에 섞여 있다. 따라서 커밋을 논리적으로 유지하려면 `git add -p` 같은 방식으로 hunk 단위 분리가 필요하다.

대표 예시는 다음과 같다.

- `ErrorCode.java`
  - `MAX_WAITING_EXCEEDED`는 `feat`
  - `ALREADY_WAITING_FOR_BOOTH`는 `refactor`

- `BoothWaitingRepository.java`
  - 기본 대기 API를 위한 조회/카운트 메서드는 `feat`
  - 동일 부스 중복 체크와 정밀 rank 계산용 메서드는 `refactor`

- `WaitingService.java`
  - 초기 API 구현 로직은 `feat`
  - 중복 부스 검증과 정밀 rank 계산은 `refactor`

이 분리는 실제 코드 의미와 Git 히스토리 의미를 가장 잘 맞춘다.

---

## 5. MR (Merge Request) 본문

```markdown
## 관련 이슈
- 작업 브랜치: `be/S14P21A207-`
- Jira 티켓: `S14P21A207-`

## 설명
* feat: 대기열(Queue) 그룹 1 API 및 핵심 정책 구현
  - 관람객 기준 대기 등록, 내 대기 목록 조회, 특정 부스 예상 대기 시간 조회 API를 추가했습니다.
  - 활성 대기 상태(`WAITING`, `CALLED`, `REGISTERED`, `ENTERED`)를 기준으로 최대 대기 수를 검증하고, 동일 부스 중복 대기를 차단하도록 보강했습니다.
  - `my_rank`는 `WAITING`만이 아니라 앞큐 상태(`CALLED`, `REGISTERED`)까지 포함해 실제 `waiting_number` 순서 기반으로 계산하도록 개선했습니다.

## 변경 유형
- [x] 신규 기능 추가
- [x] 버그 수정 / 로직 개선 (Refactoring)

## 확인 사항
- [x] 로컬 환경에서 빌드 및 테스트를 통과했나요?
- [x] 본인의 코드를 직접 리뷰했나요?

## 리뷰어 참고 사항
- 활성 대기 상태는 `WAITING`, `CALLED`, `REGISTERED`, `ENTERED` 기준으로 판단합니다.
- `my_rank`는 `WAITING`, `CALLED`, `REGISTERED` 상태에 대해 같은 부스의 더 작은 `waiting_number` 개수 + 1로 계산합니다.
- `docs/` 하위 파일과 `.gitignore` 변경은 이번 MR 범위에서 제외하는 것이 맞습니다.
```

---

## 6. 실제 커밋 시 주의사항

이번 프롬프트는 커밋을 실제로 생성하는 작업은 아니지만, 현재 워킹트리 상태상 아래 순서로 정리하는 것이 가장 안전하다.

1. `docs/`와 `.gitignore` 변경은 스테이징하지 않는다.
2. `feat` 커밋은 신규 API 골격과 기본 대기 로직만 부분 스테이징한다.
3. `refactor` 커밋은 동일 부스 중복 차단과 정밀 rank 계산 관련 hunk만 추가 스테이징한다.
4. 마지막으로 `WaitingServiceTest`를 `test` 커밋으로 올린다.

특히 `WaitingService.java`, `BoothWaitingRepository.java`, `ErrorCode.java`는 한 번에 전체 스테이징하지 말고 커밋 의도에 맞춰 나눠 담는 것이 중요하다.

---

## 7. 최종 정리

현재 변경사항은 `docs/`를 완전히 제외하고 보면, 아래 3커밋 구조가 가장 논리적이다.

1. `feat: 대기열 그룹 1 API 구현`
2. `refactor: 동일 부스 중복 대기 차단 및 실제 순번 계산 로직 반영`
3. `test: 대기열 서비스 정책 리그레션 테스트 추가`

이 구성이 좋은 이유는 다음과 같다.

- 기능 추가와 정책 보정을 시간 순서대로 읽을 수 있다.
- 리뷰어가 비즈니스 정책 2가지를 독립적으로 파악할 수 있다.
- 테스트가 어떤 정책을 보호하는지 히스토리상 명확해진다.
- 프롬프트 제약인 `docs/` 완전 제외 조건을 충족한다.
