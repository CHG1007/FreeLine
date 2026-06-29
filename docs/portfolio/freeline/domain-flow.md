# FreeLine 대기열 도메인 흐름

## 1. 방문자 흐름

### 엔트리 코드 인증

- 행사 운영자가 엔트리 코드를 발급한다.
- 방문자는 엔트리 코드를 입력해 방문자 인증을 수행한다.
- 인증 성공 시 `Visitor.active`가 false로 바뀌고 방문자 JWT가 발급된다.
- 코드 근거: `AuthService.createEntryCodesBulk`, `AuthService.visitorEnter`, `Visitor`

### 행사/부스 조회

- 방문자 앱은 내 행사 정보, 부스 목록, 부스 상세, 지도 정보를 조회한다.
- 부스 상세에는 현재 `WAITING` 수, 호출 가능 수, 호출 유효 시간, 부스 이미지, 굿즈가 포함된다.
- 코드 근거: `VisitorEventController`, `BoothController.getBooths`, `BoothService.getBooth`, `BoothMapController.getVisitorBoothMap`

### 대기 등록

- 방문자는 부스 상세 또는 지도에서 `/booths/{boothId}/waitings`로 대기를 등록한다.
- 서버는 다음 규칙을 검증한다.
  - 행사 상태가 `OPEN`이어야 한다.
  - 같은 방문자가 같은 부스에 활성 대기를 중복 등록할 수 없다.
  - 한 방문자의 활성 대기는 최대 3개다.
  - 부스별 최대 대기 수를 초과할 수 없다.
- 등록 성공 시 `WAITING` 상태와 다음 waitingNumber가 저장된다.
- 코드 근거: `WaitingService.createWaiting`

### 대기 순번 확인

- `/visitors/me/waitings`에서 내 활성 대기 목록과 `visitorQueueStatus`를 조회한다.
- 순번은 같은 부스에서 `WAITING`, `CALLED`, `REGISTERED` 상태 중 내 waitingNumber보다 작은 수를 count한 뒤 1을 더해 계산한다.
- 코드 근거: `WaitingService.getMyWaitings`, `WaitingService.resolveMyRank`

### 호출 수신

- 부스 운영자가 다음 대기자를 호출하면 `WAITING`이 `CALLED`로 바뀐다.
- 대기 이벤트는 RabbitMQ로 발행되고 FCM 소비자가 `FRONT_QUEUE_CALLED` 알림을 보낸다.
- 방문자 앱의 `WaitingCard`는 `CALLED` 상태에서 QR 스캔 액션을 보여준다.
- 코드 근거: `WaitingService.callNextWaiting`, `WaitingFcmEventConsumer.handleCalled`, `fe/freeline-user/src/components/WaitingCard.tsx`

### 준비 상태 전환

- 초기 기억의 `READY`는 코드상 상태 enum에 없다.
- 실제 구현에서는 호출된 방문자가 QR을 스캔하면 `CALLED`에서 `REGISTERED`로 전환된다.
- `REGISTERED`는 도착 확인 완료 또는 앞큐 등록 상태로 해석하는 것이 안전하다.
- 코드 근거: `QrService.scanQr`, `WaitingStatus.REGISTERED`

### 입장 완료

- 부스 운영자가 `REGISTERED` 상태인 대기를 입장 처리하면 `ENTERED`가 된다.
- `WAITING`이나 `CALLED` 상태에서 입장 처리하면 예외가 발생한다.
- 코드 근거: `WaitingService.admitWaiting`, `WaitingServiceTest.admitWaiting_*`

### 취소/만료/퇴장

- 방문자는 `ENTERED`, `EXITED`, `EXPIRED`, `CANCELED`가 아닌 대기를 취소할 수 있다.
- 운영자는 `ENTERED`, `EXITED`, `CANCELED`가 아닌 대기를 취소할 수 있다.
- 호출 유효 시간이 지난 QR 스캔은 `WaitingStatusPersistenceService.expireWaiting`을 통해 `EXPIRED`로 반영된다.
- 입장 후 이용 종료는 `EXITED`로 처리된다.
- 코드 근거: `WaitingService.cancelWaiting`, `WaitingService.cancelWaitingByAdmin`, `QrService.validateWaitingCallWindow`, `WaitingStatusPersistenceService`, `WaitingService.exitWaiting`

## 2. 부스 운영자 흐름

### 부스 대기열 조회

- 부스 운영자는 `/booth-managers/booths/{boothId}/dashboard` 또는 `/booths/me/queue`로 현재 대기열을 조회한다.
- 대시보드는 앞큐와 이용 중 고객을 분리한다.
- SSE 구독은 `/booth-managers/booths/{boothId}/subscribe`다.
- 코드 근거: `BoothManagerController`, `BoothManagerService`, `WaitingController.getBoothQueueDashboard`

### 다음 대기자 호출

- 호출 가능한 남은 슬롯은 `callCount - 현재 앞큐 수`다.
- 앞큐 상태는 `CALLED`, `REGISTERED`다.
- 같은 방문자가 다른 부스에서 `CALLED`, `REGISTERED`, `ENTERED` 상태면 호출 후보에서 제외한다.
- 호출된 대기는 `CALLED`, `calledAt`, `callExpiresAt`이 저장된다.
- 코드 근거: `WaitingService.callNextWaiting`, `WaitingService.resolveRemainingCallSlots`

### 호출 취소 또는 노쇼 처리

- 명시적인 "호출 취소" API는 별도 이름으로 확인되지 않는다.
- 운영자 대기 취소 API가 노쇼/취소 처리 역할을 한다.
- 호출 만료는 QR 스캔 시점 또는 만료 예약 consumer를 통해 `EXPIRED`로 반영된다.
- 코드 근거: `WaitingController.cancelWaitingByAdmin`, `BoothManagerController.cancelWaiting`, `WaitingExpireTaskScheduler`, `WaitingStatusPersistenceService`

### 입장 처리

- 운영자는 QR 도착 확인으로 `REGISTERED`가 된 대기만 `ENTERED`로 입장 처리할 수 있다.
- 코드 근거: `WaitingService.admitWaiting`

### 이용 종료 처리

- 부스 운영자는 `ENTERED` 상태 대기를 `EXITED`로 종료 처리할 수 있다.
- 코드 근거: `BoothManagerController.exitWaiting`, `WaitingService.exitWaitingByAdmin`

### 혼잡도 확인

- 방문자 지도와 부스 카드에서는 대기 인원 기반 혼잡도 표시가 확인된다.
- 부스 운영자/행사 운영자 리포트 화면도 존재한다.
- 행사 운영 대시보드의 일부 요약 수치는 `EventService.getEventDashboard`에 임시 집계값 주석이 있어 공개 시 주의해야 한다.
- 코드 근거: `BoothMapService.toBoothMapAreaResDto`, `fe/freeline-user/src/utils/booth-congestion.ts`, `EventService.getEventDashboard`

## 3. 행사 운영자 흐름

### 행사 생성/수정

- 행사 운영자는 행사 생성, 썸네일 업로드, 상세 조회, 상태 수정, 삭제를 수행한다.
- 행사 상태를 `OPEN`으로 바꿀 때 지도 이미지가 필요하다.
- 행사 종료/취소 시 활성 대기를 정리한다.
- 코드 근거: `EventController`, `EventService.updateEvent`

### 부스 등록/수정

- 부스 단건 등록, CSV 일괄 등록, 이미지 업로드, 정책 설정, 긴급 마감, 삭제가 가능하다.
- CSV 업로드 시 부스와 부스 관리자 계정을 함께 생성한다.
- 코드 근거: `BoothService.uploadBoothsByCsv`, `BoothController`

### 부스 지도 또는 위치 관리

- 행사 지도 이미지 업로드 후 AI Vision 분석 결과를 draft로 저장할 수 있다.
- 운영자는 부스 영역을 비율 좌표로 일괄 저장한다.
- 코드 근거: `BoothMapService.upsertEventMap`, `BoothMapService.bulkUpsertBoothMapAreas`, `MapAreaEditor`

### 전체 대기 현황 모니터링

- 행사 대시보드 API와 리포트 API가 있다.
- 다만 `EventService.getEventDashboard`의 실시간 집계는 일부 임시값으로 보이므로 "전체 실시간 대시보드 완성" 표현은 확인 필요다.
- 코드 근거: `EventController.getEventDashboard`, `ReportController`, `ReportQueryService`

## 4. 상태 전이

| 상태 | 의미 | 코드상 확인 |
| --- | --- | --- |
| `WAITING` | 일반 대기열 등록 상태 | `WaitingStatus` |
| `CALLED` | 운영자가 호출한 앞큐 상태 | `WaitingService.callNextWaiting` |
| `REGISTERED` | QR 스캔으로 도착 확인된 상태 | `QrService.scanQr` |
| `ENTERED` | 부스 입장/체험 중 | `WaitingService.admitWaiting` |
| `EXITED` | 이용 종료 | `WaitingService.exitWaitingInternal` |
| `EXPIRED` | 호출 유효 시간 만료 | `WaitingStatusPersistenceService.expireWaiting` |
| `CANCELED` | 취소 처리 | `WaitingService.cancelWaiting` |

초기 기억과 다른 점:

- `READY`는 코드상 확인되지 않는다.
- `CANCELLED`가 아니라 미국식 철자 `CANCELED`다.

## 5. 핵심 비즈니스 규칙

### 동일 부스 중복 대기 방지

- `existsByVisitorIdAndBoothIdAndStatusIn`으로 활성 상태 중복 대기를 검사한다.
- 활성 상태는 `WAITING`, `CALLED`, `REGISTERED`, `ENTERED`다.
- 코드 근거: `WaitingService.validateDuplicateWaitingAtBooth`

### 한 사용자 최대 대기 가능 수

- `MAX_ACTIVE_WAITING_COUNT = 3`으로 제한한다.
- 활성 상태 count가 3 이상이면 `MAX_WAITING_EXCEEDED` 예외가 발생한다.
- 코드 근거: `WaitingService.validateActiveWaitingCount`

### 호출 후 만료 시간

- 기본 호출 유효 시간은 180초다.
- 부스 정책 또는 행사 정책의 call valid time으로 override된다.
- 만료 시 `EXPIRED` 처리한다.
- 코드 근거: `WaitingService.DEFAULT_CALL_VALID_TIME_SECONDS`, `WaitingPolicyResolver`, `QrService.resolveWaitingCallExpiresAt`

### 부스별 대기 제한

- 부스 정책 `maxWaitingCount` 또는 행사 정책 `defaultMaxWaiting`을 사용한다.
- 기본값은 코드상 `Integer.MAX_VALUE`, DDL 기본값은 행사 정책 100으로 확인된다.
- 코드 근거: `WaitingService.validateBoothWaitingCapacity`, `EventPolicy`, `BoothPolicy`, `ddl.sql`

### 운영자 권한 검증

- 부스 운영자는 본인 부스만 접근 가능하다.
- 행사 운영자는 본인이 소유한 행사에 속한 부스만 접근 가능하다.
- 코드 근거: `BoothAccessService`

### 게스트/방문자 식별 방식

- "게스트 QR 기반 식별"은 코드상 확인되지 않는다.
- 방문자는 엔트리 코드 기반으로 `Visitor`가 생성·인증되고, JWT subject로 visitorId를 사용한다.
- QR은 방문자 식별용이라기보다 호출된 방문자의 도착 확인용이다.
- 코드 근거: `AuthService.createEntryCodesBulk`, `AuthService.visitorEnter`, `QrService.scanQr`

### QR 유효성 검증

- QR 문자열 구조, prefix, purpose, version을 검증한다.
- DB에 저장된 활성 QR의 qrKey와 일치해야 한다.
- QR 자체 만료 시간과 호출 만료 시간을 모두 확인한다.
- Redis scan lock으로 같은 visitor/booth 중복 스캔을 방어한다.
- 코드 근거: `QrService.parsePayload`, `QrService.validatePayloadPrefix`, `QrService.getActiveBoothQr`, `QrService.validateWaitingCallWindow`

### 동시성 제어

- QR 스캔 중복은 Redis `setIfAbsent` 락으로 방어한다.
- 대기 등록 순번은 현재 최대 waitingNumber 조회 후 +1로 계산한다.
- 대기 등록 시 명시적 DB 락, 유니크 인덱스, 분산락은 확인되지 않는다.
- 포트폴리오에서는 "동시성 위험을 인식하고 일부 경로에 Redis 락을 적용했다" 정도가 안전하다.
