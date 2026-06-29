# 포트폴리오용 트러블슈팅 후보

## 1. 대기열 중복 등록과 최대 대기 개수 방어

- 문제: 방문자가 같은 부스에 여러 번 대기하거나, 여러 부스에 과도하게 동시 대기하면 현장 운영자의 호출 대상과 방문자 순번이 꼬일 수 있다.
- 원인: 모바일 화면에서 중복 클릭, 네트워크 재시도, 사용자가 여러 부스를 동시에 예약하는 사용 흐름이 가능하다.
- 해결: `WaitingService.createWaiting`에서 동일 부스 활성 대기 여부, 방문자 활성 대기 개수, 부스별 최대 대기 수를 순서대로 검증한다. 활성 대기 상태는 `WAITING`, `CALLED`, `REGISTERED`, `ENTERED`로 정의했고, 사용자 최대 활성 대기는 3개로 제한했다.
- 결과: 같은 방문자의 동일 부스 중복 대기와 최대 대기 개수 초과를 API 레벨에서 방어한다.
- 코드 근거: `WaitingService.validateDuplicateWaitingAtBooth`, `validateActiveWaitingCount`, `validateBoothWaitingCapacity`, `WaitingServiceTest.createWaiting_fail_*`
- 정량 수치 TODO: TODO_METRIC
- 포트폴리오 문장: "대기 등록 시 동일 부스 중복, 1인 최대 3개 활성 대기, 부스별 최대 대기 수를 검증해 운영자가 처리해야 할 비정상 대기 데이터를 줄였습니다."

주의: 대기 순번 자체는 `findTopByBoothIdOrderByWaitingNumberDesc` 후 +1로 계산한다. DB 락이나 유니크 제약 기반 순번 동시성 보장은 코드상 확인되지 않으므로 "완전한 동시성 보장"이라고 쓰지 않는다.

## 2. 호출 후 도착 확인 상태 전이 방어

- 문제: 호출되지 않은 사용자가 QR을 스캔하거나, 호출 시간이 지난 사용자가 입장 처리되면 부스 운영 흐름이 무너질 수 있다.
- 원인: QR은 물리적으로 노출될 수 있고, 방문자가 호출 전후 언제든 스캔을 시도할 수 있다.
- 해결: `QrService.scanQr`에서 활성 QR과 `CALLED` 상태 대기를 함께 검증한다. 호출 유효 시간이 지났으면 `WaitingStatusPersistenceService.expireWaiting`으로 `EXPIRED` 반영을 시도하고 예외를 반환한다. 입장 처리는 `REGISTERED` 상태에서만 허용한다.
- 결과: `WAITING → CALLED → REGISTERED → ENTERED → EXITED` 흐름을 코드로 강제한다.
- 코드 근거: `QrService.scanQr`, `QrService.validateWaitingCallWindow`, `WaitingStatusPersistenceService`, `WaitingService.admitWaiting`, `QrServiceTest`, `WaitingServiceTest.admitWaiting_*`
- 정량 수치 TODO: TODO_METRIC
- 포트폴리오 문장: "호출 이후 QR 도착 확인과 입장 처리를 분리해, 호출되지 않은 사용자나 만료된 호출이 입장으로 이어지지 않도록 상태 전이를 방어했습니다."

## 3. 운영자 화면 실시간 갱신과 서버 인스턴스 확장 문제

- 문제: 부스 운영자 화면은 대기 호출, 도착 확인, 입장, 취소가 즉시 반영되어야 한다. 단일 서버 메모리의 SSE emitter만 사용하면 여러 백엔드 인스턴스에서 이벤트 전달이 누락될 수 있다.
- 원인: SSE 연결은 각 서버 인스턴스 메모리에 저장되므로, 대기 이벤트를 처리한 인스턴스와 SSE 연결을 가진 인스턴스가 다를 수 있다.
- 해결: 대기 상태 변경을 RabbitMQ 이벤트로 발행하고, SSE consumer가 이벤트를 부스별 payload로 변환한 뒤 Redis channel에 publish한다. 각 인스턴스는 Redis pattern topic을 subscribe하여 자기 인스턴스의 SSE emitter에 broadcast한다.
- 결과: RabbitMQ로 이벤트 소비를 분리하고 Redis pub/sub로 인스턴스 간 SSE 브로드캐스트를 보완한다.
- 코드 근거: `WaitingEventPublisher`, `RabbitMqConfig`, `BoothManagerWaitingEventConsumer`, `BoothManagerSseService`, `BoothManagerRedisConfig`, `BoothManagerRedisSubscriber`
- 정량 수치 TODO: TODO_METRIC
- 포트폴리오 문장: "SSE emitter가 서버 로컬 메모리에 묶이는 한계를 Redis pub/sub로 보완해, 대기 상태 변경 이벤트를 부스 운영자 화면에 안정적으로 전달하도록 설계했습니다."

## 4. QR 중복 스캔과 재발급 남용 방지

- 문제: 같은 방문자가 QR 스캔을 연속 요청하거나 운영자가 QR 재발급을 반복하면 상태 변경 중복과 QR 관리 혼선이 발생할 수 있다.
- 원인: 모바일 네트워크 재시도, 버튼 중복 클릭, 운영자 실수로 같은 요청이 짧은 시간 안에 반복될 수 있다.
- 해결: QR 스캔 시 Redis `setIfAbsent`로 `qr:scan:lock:booth:{boothId}:visitor:{visitorId}` 락을 획득한다. QR 재발급은 `qr:booth:{boothId}:reissue:cooldown` 키로 cooldown을 적용한다.
- 결과: 같은 booth/visitor의 중복 스캔 요청과 같은 booth의 과도한 재발급을 짧은 TTL로 방어한다.
- 코드 근거: `QrService.scanQr`, `QrService.validateReissueCooldown`, `QrService.setReissueCooldown`, `application.yml`의 `scan-lock-seconds`, `reissue-cooldown-seconds`
- 정량 수치 TODO: TODO_METRIC
- 포트폴리오 문장: "Redis TTL 키를 이용해 QR 스캔 중복 요청과 재발급 반복을 방어하고, QR 상태 변경의 중복 가능성을 줄였습니다."

## 5. 지도 위 부스 위치와 혼잡도 표시 문제

- 문제: 행사장 지도 이미지는 화면 크기와 기기 비율에 따라 달라지므로 픽셀 좌표를 그대로 저장하면 부스 영역이 틀어질 수 있다.
- 원인: 모바일 앱, 관리자 웹, 이미지 원본 크기, 반응형 레이아웃의 표시 크기가 서로 다르다.
- 해결: 부스 영역을 `xRatio`, `yRatio`, `widthRatio`, `heightRatio` 비율 값으로 저장한다. 방문자 지도 응답에는 부스별 waitingCount와 estimatedWaitTime을 함께 내려준다.
- 결과: 지도 이미지 크기가 바뀌어도 같은 상대 위치에 부스 영역을 표시할 수 있고, 방문자는 지도에서 부스별 대기 인원과 혼잡도를 확인할 수 있다.
- 코드 근거: `BoothMapArea`, `BoothMapService.bulkUpsertBoothMapAreas`, `BoothMapService.toBoothMapAreaResDto`, `EventMapCanvas`, `MapAreaEditor`
- 정량 수치 TODO: TODO_METRIC
- 포트폴리오 문장: "지도 위 부스 영역을 픽셀이 아닌 비율 좌표로 저장해 다양한 화면 크기에서도 부스 위치와 대기 현황을 일관되게 표시했습니다."
