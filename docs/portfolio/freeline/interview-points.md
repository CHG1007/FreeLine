# FreeLine 예상 면접 질문과 답변 초안

## FreeLine 프로젝트를 한 문장으로 설명해 주세요.

- 답변 초안: FreeLine은 축제·박람회 현장에서 방문자가 모바일로 부스 대기열에 등록하고, 부스 운영자가 호출·QR 도착 확인·입장·취소 상태를 실시간으로 관리할 수 있도록 만든 대기열 관리 서비스입니다.
- 코드 근거: `WaitingController`, `BoothManagerController`, `QrService`, `BoothMapController`
- 보완 필요 사항: 실제 행사명, 개발 기간, 팀 규모, 본인 담당 범위
- 말하면 안 되는 과장 표현: "현장에 완전히 상용 적용된 서비스"는 확인 필요

## 대기열 시스템에서 가장 중요한 비즈니스 규칙은 무엇이었나요?

- 답변 초안: 동일 부스 중복 대기 방지, 1인 최대 3개 활성 대기 제한, 부스별 최대 대기 수 제한, 호출 후 QR 도착 확인을 거쳐야 입장할 수 있는 상태 전이가 핵심이었습니다.
- 코드 근거: `WaitingService.validateDuplicateWaitingAtBooth`, `validateActiveWaitingCount`, `validateBoothWaitingCapacity`, `admitWaiting`
- 보완 필요 사항: 정책 값이 실제 현장에서 어떻게 정해졌는지
- 말하면 안 되는 과장 표현: "모든 예외 상황을 완벽히 처리"

## 동시에 여러 사용자가 대기 등록하면 순번은 어떻게 보장하나요?

- 답변 초안: 현재 구현은 부스별 마지막 waitingNumber를 조회한 뒤 1을 더해 저장하고, 트랜잭션 안에서 등록 로직을 처리합니다. 다만 코드상 명시적인 DB 락이나 유니크 제약 기반 순번 보장은 확인되지 않아, 고트래픽 상황에서는 `booth_id, waiting_number` unique index와 pessimistic lock 또는 Redis 분산락 보완이 필요합니다.
- 코드 근거: `WaitingService.createWaiting`, `BoothWaitingRepository.findTopByBoothIdOrderByWaitingNumberDesc`
- 보완 필요 사항: 실제 부하 테스트와 동시성 보완 여부
- 말하면 안 되는 과장 표현: "동시 등록에도 순번이 절대 중복되지 않습니다."

## 동일 부스 중복 대기는 어떻게 막았나요?

- 답변 초안: 방문자 id와 부스 id, 활성 상태 목록을 기준으로 `existsByVisitorIdAndBoothIdAndStatusIn`을 조회해 이미 활성 대기가 있으면 예외를 발생시켰습니다.
- 코드 근거: `WaitingService.validateDuplicateWaitingAtBooth`, `BoothWaitingRepository.existsByVisitorIdAndBoothIdAndStatusIn`
- 보완 필요 사항: DB unique constraint 추가 여부
- 말하면 안 되는 과장 표현: "DB 제약까지 완비했습니다." 코드상 확인되지 않음

## 한 사용자가 여러 부스에 동시에 대기할 수 있나요?

- 답변 초안: 가능합니다. 다만 활성 대기는 최대 3개로 제한했고, 다른 부스에서 앞큐 또는 입장 중이면 새 호출 후보에서 제외해 현장 이동 충돌을 줄였습니다.
- 코드 근거: `MAX_ACTIVE_WAITING_COUNT = 3`, `OTHER_BOOTH_FRONT_QUEUE_STATUSES`, `WaitingService.callNextWaiting`
- 보완 필요 사항: 실제 UX에서 제한 안내 문구
- 말하면 안 되는 과장 표현: "여러 부스 동시 체험을 완벽히 방지"

## 대기 상태는 어떻게 전이되나요?

- 답변 초안: 등록 시 `WAITING`, 운영자 호출 시 `CALLED`, 방문자가 QR로 도착 확인하면 `REGISTERED`, 운영자가 입장 처리하면 `ENTERED`, 이용 종료 시 `EXITED`가 됩니다. 예외 상태로 `EXPIRED`와 `CANCELED`가 있습니다.
- 코드 근거: `WaitingStatus`, `WaitingService`, `QrService`
- 보완 필요 사항: 포트폴리오 화면에는 상태 전이 다이어그램 추가 권장
- 말하면 안 되는 과장 표현: "`READY` 상태를 사용했습니다." 실제 상태명은 `REGISTERED`

## 호출 후 사용자가 오지 않으면 어떻게 처리하나요?

- 답변 초안: 호출 시 `callExpiresAt`을 저장하고, QR 스캔 시 호출 유효 시간을 검사합니다. 만료된 호출이면 `WaitingStatusPersistenceService.expireWaiting`으로 `EXPIRED` 반영을 시도하고 QR 스캔은 실패시킵니다. RabbitMQ 기반 만료 예약 처리도 구성되어 있습니다.
- 코드 근거: `WaitingService.callNextWaiting`, `QrService.validateWaitingCallWindow`, `WaitingExpireTaskScheduler`, `WaitingStatusPersistenceService`
- 보완 필요 사항: 실제 만료 task 동작 로그/운영 수치
- 말하면 안 되는 과장 표현: "만료 처리가 항상 정확한 초 단위로 실행됩니다."

## 실시간 대기 현황은 어떻게 전달했나요?

- 답변 초안: 대기 상태 변경을 도메인 이벤트로 만들고 RabbitMQ exchange로 발행합니다. SSE consumer가 부스 운영자 화면용 이벤트로 변환한 뒤 Redis pub/sub를 통해 각 서버 인스턴스의 SSE emitter에 전달합니다.
- 코드 근거: `WaitingEventDispatcher`, `WaitingEventPublisher`, `BoothManagerWaitingEventConsumer`, `BoothManagerSseService`
- 보완 필요 사항: 프론트 SSE 재연결 정책
- 말하면 안 되는 과장 표현: "방문자 앱도 SSE로 실시간 갱신됩니다." 방문자 SSE는 확인되지 않음

## SSE와 WebSocket 중 어떤 방식을 사용했고 이유는 무엇인가요?

- 답변 초안: 코드상 부스 운영자 화면은 SSE를 사용했습니다. 운영자 화면은 서버가 대기열 변경을 단방향으로 push하는 용도라 WebSocket의 양방향 연결보다 SSE가 단순하고 적합하다고 설명할 수 있습니다.
- 코드 근거: `SseEmitter`, `MediaType.TEXT_EVENT_STREAM_VALUE`, `useWaitingSSE.ts`
- 보완 필요 사항: 실제 선택 배경은 팀 의사결정 확인 필요
- 말하면 안 되는 과장 표현: "WebSocket을 구현했습니다."

## FCM은 어떤 상황에서 사용했나요?

- 답변 초안: 방문자 앱의 푸시 알림에 사용했습니다. 호출 시 `FRONT_QUEUE_CALLED`, 호출 중간 QR 체크 리마인더, 호출 만료, 입장 후 퇴장 필요 알림을 처리합니다.
- 코드 근거: `PushNotificationService`, `WaitingFcmEventConsumer`, `PushNotificationType`
- 보완 필요 사항: 실제 알림 수신 화면 캡처
- 말하면 안 되는 과장 표현: "FCM 도달률을 보장했습니다."

## Redis는 어디에 사용했나요?

- 답변 초안: 인증에서는 refresh token, logout blacklist, 이메일 인증 코드/완료 상태에 사용했고, QR에서는 중복 스캔 lock과 재발급 cooldown에 사용했습니다. 또한 부스 운영자 SSE 이벤트를 여러 서버 인스턴스에 브로드캐스트하기 위한 pub/sub에도 사용했습니다.
- 코드 근거: `AuthService`, `JwtAuthenticationFilter`, `QrService`, `BoothManagerSseService`, `BoothManagerRedisConfig`
- 보완 필요 사항: Redis 장애 시 fallback 정책
- 말하면 안 되는 과장 표현: "Redis가 대기열 저장소입니다."

## QR은 어떤 역할을 하나요?

- 답변 초안: QR은 방문자 식별 자체보다는 호출된 방문자의 현장 도착 확인 역할입니다. QR payload를 서버에서 검증하고, 해당 부스에서 `CALLED` 상태인 방문자 대기만 `REGISTERED`로 전환합니다.
- 코드 근거: `QrService.scanQr`, `QrCodeUtil`, `QrPurpose.FRONT_QUEUE_ARRIVAL`
- 보완 필요 사항: QR 화면 캡처와 시연 흐름
- 말하면 안 되는 과장 표현: "게스트 QR만으로 방문자를 식별합니다."

## 행사장 지도와 부스 위치는 어떻게 관리했나요?

- 답변 초안: 행사 지도 이미지를 업로드하고, 각 부스 영역을 `xRatio`, `yRatio`, `widthRatio`, `heightRatio` 비율 좌표로 저장했습니다. 이렇게 하면 화면 크기가 달라도 지도 위 같은 상대 위치에 부스 영역을 표시할 수 있습니다.
- 코드 근거: `BoothMapService`, `EventMap`, `BoothMapArea`, `MapAreaEditor`, `EventMapCanvas`
- 보완 필요 사항: 지도 편집 전후 이미지 자료
- 말하면 안 되는 과장 표현: "AI가 부스 위치를 완전 자동 매핑합니다."

## 예상 대기시간 또는 혼잡도는 어떻게 계산했나요?

- 답변 초안: 예상 대기 시간은 현재 활성 대기 수와 부스/행사 정책의 체류 시간 seconds를 곱해 분 단위로 올림 계산합니다. 방문자 화면의 혼잡도는 대기 인원과 긴급 마감 여부를 기준으로 표시합니다.
- 코드 근거: `WaitingService.getExpectedWaitingTime`, `BoothMapService.calculateEstimatedWaitTime`, `booth-congestion.ts`
- 보완 필요 사항: 혼잡도 threshold 값 설명
- 말하면 안 되는 과장 표현: "머신러닝으로 대기시간을 예측했습니다."

## 운영자 권한은 어떻게 분리했나요?

- 답변 초안: 역할은 `EVENT_ADMIN`, `BOOTH_ADMIN`, `VISITOR`로 나누고, 부스 접근은 `BoothAccessService`에서 검증합니다. 행사 운영자는 자신이 소유한 행사에 속한 부스만, 부스 운영자는 본인 부스만 접근할 수 있습니다.
- 코드 근거: `Role`, `BoothAccessService`, `EventService.validateEventOwnership`
- 보완 필요 사항: 보안 설정의 `permitAll` 범위와 실제 운영 보완 여부
- 말하면 안 되는 과장 표현: "모든 API가 URL 레벨에서 엄격히 막혀 있습니다."

## 포트폴리오에서 과장하면 안 되는 부분은 무엇인가요?

- 답변 초안: Redis 기반 대기열이라고 표현하면 안 됩니다. 대기열 원장은 DB입니다. 또한 `READY` 상태가 아니라 `REGISTERED` 상태를 사용했고, 대기 순번 동시성은 명시적 lock이 확인되지 않으므로 완전 보장이라고 말하면 안 됩니다. 행사 운영 대시보드 일부는 임시 집계값이 있어 실시간 전체 대시보드라고 과장하지 않아야 합니다.
- 코드 근거: `WaitingService`, `WaitingStatus`, `EventService.getEventDashboard`
- 보완 필요 사항: 실제 구현 완료 여부 재확인
- 말하면 안 되는 과장 표현: "상용 수준의 완전한 실시간 혼잡도 분석 플랫폼"
