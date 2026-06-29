# 🎡 대기열 자동화 흐름 분석 리포트

## 1. 실시간 대기 순번 계산 방식

현재 `Waiting` 도메인의 순번 모델은 **완전 정적 방식도 아니고, 완전 동적 방식도 아닌 혼합형**이다.

핵심은 다음 두 값이 서로 다르다는 점이다.

- `waitingNumber`
  - 대기 등록 시 DB에 저장되는 고정 번호
  - `createWaiting()`에서 `findTopByBoothIdOrderByWaitingNumberDesc()`로 마지막 번호를 읽어 `+1` 해서 부여한다.
  - 즉, 발급 번호 자체는 정적이다.
- `currentRank` / `myRank`
  - 사용자가 조회할 때 계산되는 현재 순위
  - DB의 `waitingNumber`를 그대로 보여주는 것이 아니라, 내 앞에 있는 유효 대기 건 수를 쿼리로 다시 계산한다.

### 1-1. 순번 계산은 실시간 동적 계산인가?

결론은 **예, 사용자가 체감하는 현재 순번은 동적 계산**이다.

근거:

- `WaitingService.resolveMyRank()`
  - `countByBoothIdAndStatusInAndWaitingNumberLessThan(...) + 1`
  - 즉, 같은 부스에서
    - 내 `waitingNumber`보다 작고
    - 아직 순번 계산 대상 상태(`WAITING`, `CALLED`, `REGISTERED`)인 대기자 수를 세서
    - 내 현재 순위를 계산한다.
- 이 방식은 앞사람이 `ENTERED`, `EXITED`, `CANCELED`, `EXPIRED`로 빠지면 카운트 대상에서 제외되므로, 내 순위가 자동으로 줄어든다.

즉, **DB에 저장된 `waitingNumber`는 그대로 두되, 화면에 보여주는 현재 순번은 실시간 count 쿼리로 줄어드는 구조**다.

### 1-2. 예상 대기 시간도 동적으로 계산되는가?

부분적으로 그렇다.

- `WaitingService.getExpectedWaitingTime()`는
  - `countByBoothIdAndStatus(boothId, WaitingStatus.WAITING)`
  - 즉, 아직 뒤쪽 줄에 있는 `WAITING` 상태 인원 수만 세어 `currentRank`처럼 사용한다.
- 여기에 `BoothPolicy.stayTime`을 곱해 예상 분 단위를 계산한다.

따라서 예상 대기 시간 역시 저장된 정적 값이 아니라, **조회 시점의 대기열 상태를 다시 읽어 계산하는 동적 값**이다.

다만 여기에는 중요한 차이가 있다.

- `내 순번(myRank)` 계산은 `WAITING`, `CALLED`, `REGISTERED`를 포함한다.
- `예상 대기 시간(currentRank)` 계산은 `WAITING`만 포함한다.

즉, 이 시스템은 “순위”와 “예상 시간”을 같은 기준으로 계산하지 않는다.  
이 부분은 운영상 의도일 수 있지만, 프론트에서 해석을 잘못하면 혼선이 생길 수 있다.

### 1-3. 앞사람이 빠질 때 내 번호가 실제로 DB에서 10번 -> 9번 -> 5번처럼 바뀌는가?

**아니오. 보이는 순위만 줄어들고, 저장된 `waitingNumber`는 대부분 그대로 유지된다.**

예외는 `postponeWaiting()` 뿐이다.

- 일반적인 취소/입장/퇴장 시:
  - 상태만 바뀐다.
  - `waitingNumber` 재정렬 로직은 없다.
- 순번 미루기(`postponeWaiting`) 시:
  - 바로 다음 `WAITING` 상태 대기자와 `waitingNumber`를 swap 한다.
  - 즉, 이 경우에만 물리적인 번호 변경이 일어난다.

정리하면:

- 큐의 “정렬 기준”은 정적 번호(`waitingNumber`)
- 사용자가 체감하는 “현재 순번”은 동적 count
- 취소/퇴장 때문에 번호 자체를 압축 재배열하지는 않음

따라서 “알아서 번호가 줄어든다”는 사용자 경험은 **실시간 계산 덕분에 일부 충족되지만**, 그 구현 방식은 “번호 재정렬”이 아니라 “현재 순위 재계산”이다.

## 2. 상태 전이 자동화 여부 (앞사람 이탈 -> 뒷사람 호출)

결론부터 말하면 **자동 승급 로직은 현재 없다.**

즉, 앞사람이 빠졌다고 해서 시스템이 알아서 다음 사람을 `CALLED`로 올려주지 않는다.  
다음 사람을 호출하려면 **관리자가 명시적으로 `callNextWaiting()` 계열 API를 다시 호출해야 한다.**

### 2-1. 현재 실제 호출 로직

실제 호출은 `WaitingService.callNextWaiting()` 하나로 수행된다.

- 이 메서드는
  - `WAITING` 상태 목록을 `waitingNumber asc`로 가져오고
  - 다른 부스 front queue(`CALLED`, `REGISTERED`, `ENTERED`)에 걸려 있지 않은 첫 후보를 찾은 뒤
  - 그 대기건 하나만 `CALLED`로 바꾼다.

즉, 호출은 명백히 **명시적 액션 기반 수동 처리**다.

### 2-2. 앞사람 상태 변경 시 자동으로 다음 사람이 호출되는가?

현재 스캔 결과 기준으로는 **아니다.**

다음 상태 변경 메서드들을 보면 모두 “현재 대상 waiting의 상태만 변경”하고 끝난다.

- `cancelWaiting()` -> `CANCELED`
- `cancelWaitingByAdmin()` -> `CANCELED`
- `admitWaiting()` -> `REGISTERED -> ENTERED`
- `exitWaiting()` -> `ENTERED -> EXITED`
- `QrService.scanQr()` -> `CALLED -> REGISTERED`
- `QrService.validateWaitingCallWindow()` -> 만료 시 `EXPIRED`

하지만 이 어디에서도 아래 같은 후속 로직이 없다.

- “front queue 자리가 비었는지 확인”
- “다음 대기자를 찾아 자동 호출”
- “이벤트 발행 후 후속 승급 처리”
- “스케줄러가 주기적으로 대기열 보정”

즉, **상태 전이는 구현되어 있지만, 상태 전이 이후 큐를 자동으로 이어 붙이는 오케스트레이션이 없다.**

### 2-3. 이벤트 리스너, 스케줄러, 비동기 승급 처리 존재 여부

검색 기준으로 `@Scheduled`, `@EventListener`, `@TransactionalEventListener`, 도메인 이벤트 기반 자동 승급 로직은 확인되지 않았다.

이 말은 곧 다음을 의미한다.

- 어떤 사용자가 취소해도 다음 사람 자동 호출 없음
- 어떤 사용자가 입장해도 다음 사람 자동 호출 없음
- 어떤 사용자가 퇴장해도 다음 사람 자동 호출 없음
- 호출 만료가 발생해도 다음 사람 자동 호출 없음

### 2-4. BoothManagerService는 자동화 역할을 하는가?

아니다. `BoothManagerService`는 자동 승급기가 아니라 **수동 호출 API에 SSE 통지만 덧붙인 래퍼**에 가깝다.

- `BoothManagerService.callNextWaiting()`
  - 내부적으로 `waitingService.callNextWaiting(boothId)` 호출
  - 그 후 `boothManagerSseService.publishQueueUpdated(...)` 수행

즉, 관리자 화면 갱신은 하되, “앞사람이 빠졌으니 시스템이 자동으로 다음 사람을 부른다”는 로직은 아니다.

### 2-5. 현재 구조에서 실제 운영 플로우는 어떻게 되는가?

현재 코드 기준 현실적인 플로우는 아래와 같다.

1. 사용자가 대기 등록한다.
2. 사용자의 `waitingNumber`가 발급된다.
3. 현재 순번 조회 시에는 실시간 count로 줄어든 순위를 본다.
4. 하지만 실제 호출(`CALLED`)은 관리자가 `callNextWaiting()`를 눌러야 발생한다.
5. 이후 QR 스캔, 입장, 퇴장, 취소가 일어나도 다음 사람은 자동 호출되지 않는다.
6. 다시 관리자가 다음 호출 API를 눌러야 큐가 앞으로 진행된다.

즉, 현재 시스템은 **“순번 조회는 반자동(dynamic), 상태 승급은 수동(manual)”** 구조다.

## 3. 완전 자동화 큐 구현을 위한 보완점

현재 코드가 사용자 기대 수준인 “알아서 번호가 줄고, 내 차례가 되면 알아서 호출되는 큐”에 도달하려면 아래 비즈니스 로직이 추가되어야 한다.

### 3-1. 상태 이탈 후 자동 승급 오케스트레이션

가장 큰 공백은 이것이다.

다음 이벤트가 발생하면 시스템이 자동으로 후속 호출을 이어가야 한다.

- `WAITING -> CANCELED`
- `CALLED -> REGISTERED`
- `REGISTERED -> ENTERED`
- `ENTERED -> EXITED`
- `CALLED -> EXPIRED`

현재는 상태만 바뀌고 끝나므로, 아래 같은 후속 처리기가 필요하다.

- `QueueAutomationService`
- 도메인 이벤트 기반 후처리
- 트랜잭션 커밋 후 비동기 승급 처리

최소 동작 예시는 다음과 같다.

1. 누군가가 `ENTERED` 또는 `EXITED`로 빠짐
2. 현재 front queue 인원 수 확인
3. `callCount` 정책보다 비어 있으면 `WAITING`에서 다음 후보 자동 `CALLED`
4. 다른 부스 front queue 차단 조건도 동일하게 적용

### 3-2. `callCount` 정책을 실제 호출 로직에 반영해야 함

현재 `BoothPolicy.callCount`는 조회/표시 쪽에는 보이지만, 실제 호출 로직에는 거의 반영되지 않는다.

- `BoothService.getBoothQueue()`에서는 `frontQueueLimit`로 사용됨
- 하지만 `WaitingService.callNextWaiting()`는 언제나 한 명만 `CALLED`로 바꾼다.
- 또한 현재 front queue에 이미 몇 명이 있는지 확인하지도 않는다.

즉 지금 구조에서는:

- “front queue 최대 5명까지 유지” 같은 정책을 화면에는 보여줄 수 있어도
- 실제 백엔드 자동 운영 로직으로는 사용하지 못한다.

완전 자동화를 하려면 최소한 아래가 필요하다.

- 현재 `CALLED + REGISTERED` 인원 수 조회
- `callCount`까지 빈 슬롯 수 계산
- 빈 슬롯 수만큼 다음 후보들을 자동 호출

### 3-3. 만료 처리의 자동화가 필요함

현재 `CALLED` 대기자의 만료(`EXPIRED`)는 사실상 자동 처리되지 않는다.

- `QrService.validateWaitingCallWindow()` 안에서만 만료를 검사한다.
- 즉, 사용자가 QR을 스캔하려고 시도할 때만 만료 여부가 평가된다.

이 구조의 문제:

- 호출 시간이 지나도 사용자가 아무 액션을 안 하면 `CALLED`가 그대로 남을 수 있다.
- 그러면 front queue 슬롯이 점유된 채로 stale 상태가 된다.
- 당연히 다음 사람 자동 호출도 이어지지 않는다.

필요한 보완:

- 스케줄러 또는 주기적 배치로 `callExpiresAt < now` 인 `CALLED` 건을 `EXPIRED` 처리
- `EXPIRED` 처리 직후 front queue 보충 호출 수행

### 3-4. 취소/퇴장/입장 후 큐 재평가가 필요함

현재는 사용자의 순번 조회만 동적으로 바뀌고, 운영 큐 자체는 후속 평가를 하지 않는다.

예를 들면:

- 앞사람이 취소했다.
  - 내 `myRank`는 줄어든다.
  - 하지만 내 상태는 그대로 `WAITING`
  - 관리자가 다시 호출하기 전까지 나는 계속 기다린다.
- 앞 front queue 사용자가 입장했다.
  - front queue에 빈자리가 생길 수 있다.
  - 하지만 다음 사람은 자동 호출되지 않는다.
- 체험 중 사용자가 퇴장했다.
  - 실제 부스 수용 가능 슬롯이 늘어났을 수 있다.
  - 그래도 큐는 자동으로 움직이지 않는다.

즉, 현재 시스템은 **조회값만 동적이고 운영 상태는 수동**이다.

### 3-5. 번호 모델과 순위 모델을 분리해 명확히 운영해야 함

현재 구조는 실용적이지만, 운영 규칙을 더 명확히 하지 않으면 혼선이 생길 수 있다.

- `waitingNumber`
  - 발급 번호, 정렬 기준, 거의 변하지 않는 식별성 있는 번호
- `currentRank`
  - 실시간 순위, 사용자에게 보여줄 값

이 둘을 분리하는 것은 맞지만, 프론트/기획/운영 모두 같은 의미로 받아들여야 한다.

보완 포인트:

- API 문서에서 `waitingNum`과 `currentRank`의 의미 차이를 분명히 설명
- 사용자 화면에서는 “내 번호”와 “현재 순서”를 혼동하지 않도록 표기 분리
- 필요하면 응답 필드 명도 더 명확히 정리

### 3-6. 자동화 테스트가 필요함

현재 `WaitingServiceTest`는 잘 작성되어 있지만, 주로 개별 메서드의 단건 상태 전이만 검증한다.

확인된 범위:

- 대기 등록
- 다음 호출
- 취소
- 미루기
- 입장
- 퇴장
- 내 대기 목록
- 예상 대기 시간

하지만 아직 없는 테스트:

- 취소 후 자동 다음 호출
- 입장 후 front queue 자동 보충
- 퇴장 후 자동 보충
- 만료 스케줄러 동작
- `callCount`만큼 동시 front queue 유지

즉, 완전 자동화를 구현하려면 서비스 추가뿐 아니라 통합 시나리오 테스트도 반드시 같이 들어가야 한다.

## 4. 종합 결론

현재 Freeline의 `Waiting` 도메인은 다음처럼 정리할 수 있다.

- 대기 번호(`waitingNumber`)는 정적으로 저장된다.
- 하지만 사용자가 보는 현재 순번(`myRank`, `currentRank`)은 count 쿼리로 동적으로 계산된다.
- 그래서 앞사람이 빠지면 “내 순번이 줄어드는 것처럼 보이는 경험”은 이미 어느 정도 구현되어 있다.
- 반면 “내 차례가 되면 시스템이 알아서 `CALLED`로 올려주는 자동 승급”은 구현되어 있지 않다.
- 실제 호출은 여전히 관리자의 `callNextWaiting()` 수동 API 호출에 의존한다.

즉, 현재 큐 시스템은 **순번 계산은 반자동으로 잘 되어 있지만, 상태 전이 자동화는 아직 미완성**이다.

사용자 기대 수준의 완전 자동화 큐를 만들려면 최소한 아래 3가지는 필수다.

1. 상태 이탈 후 큐 재평가 및 자동 호출 서비스 추가
2. `callCount` 정책을 실제 호출 로직에 반영
3. `CALLED` 만료를 배치/스케줄러로 자동 정리하고 후속 승급 연결

## 5. 실행 및 검증 결과

이번 분석에서 아래 작업을 직접 수행했다.

```bash
rg -n --hidden -S "class WaitingService|resolveMyRank|callNextWaiting|countByBoothIdAndStatusInAndWaitingNumberLessThan" src/main/java/com/freeline/domain/waiting src/main/java/com/freeline/domain/booth
rg -n --hidden -S "@Scheduled|EventListener|TransactionalEventListener|callNextWaiting\(|WaitingStatus.EXPIRED" src/main/java/com/freeline
./gradlew test --tests com.freeline.domain.waiting.service.WaitingServiceTest
```

검증 결과:

- 순번 계산용 count 쿼리와 정렬 기준 `waitingNumber`를 확인했다.
- 자동 승급용 이벤트 리스너/스케줄러는 확인되지 않았다.
- `WaitingServiceTest`는 통과했다.
  - 결과: `BUILD SUCCESSFUL`

따라서 본 리포트의 결론은 단순 추정이 아니라, 실제 코드 스캔과 테스트 실행 결과를 기반으로 한 판단이다.
