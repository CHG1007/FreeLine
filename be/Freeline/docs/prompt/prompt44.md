# Role
당신은 프로젝트의 전체 아키텍처를 파악하고, 각 도메인 간의 결합도를 분석하는 수석 백엔드 아키텍트입니다.

# Context
현재 우리 프로젝트(`Freeline`)의 `ErrorCode.java`를 보면 `PUSH_NOTIFICATION_TOKEN_NOT_FOUND`, `PUSH_NOTIFICATION_SEND_FAILED` 등 FCM(Firebase Cloud Messaging) 또는 푸시 알림과 관련된 에러 코드들이 존재합니다.
이는 다른 팀원이 알림 기능을 어느 정도 구현해 두었다는 것을 의미합니다.

우리는 관람객이 부스 대기열에서 **호출(`CALLED`) 상태로 변경될 때 실제로 사용자에게 알림이 가는지**, 그리고 현재 알림 시스템이 어느 수준까지 완성되어 있는지 파악하려고 합니다.

# Target Path
- 백엔드 코드 위치: `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\domain`
- 위 경로 하위에서 `notification`, `push`, `fcm`, `alarm` 등 알림과 관련된 패키지 전체를 스캔하십시오.
- 또한, `waiting\service\WaitingService.java` 파일도 함께 스캔하여 연동 여부를 확인하십시오.

# Task
다음 3가지 항목에 대해 코드를 분석하고 보고서를 작성해 주십시오.

**1. 알림 시스템 구현 현황 (Progress Check)**
- FCM 연동 설정(Config)이나 알림 발송용 Service(예: `NotificationService`, `FcmService` 등)가 실제로 구현되어 있습니까?
- 클라이언트(사용자)의 FCM 디바이스 토큰을 저장하고 관리하는 로직(Entity, Controller)이 존재합니까?

**2. 대기열(Waiting) 도메인과의 연동 여부 (Integration Check)**
- `WaitingService`에서 대기자를 호출하는 로직(예: 관리자의 `CALLED` 처리)이 실행될 때, 이 알림 서비스의 메서드를 호출하여 실제로 푸시 알림을 쏘는 코드가 연결되어 있습니까?
- 아니면 아직 알림 시스템만 만들어져 있고, `Waiting` 도메인 쪽에서는 호출을 안 하고 있는(단절된) 상태입니까?

**3. 보완 필요 사항 (To-Do / Tech Debt)**
- 코드에 남아있는 `TODO` 주석이나, 완벽한 알람 플로우를 위해 추가로 구현/수정해야 할 부분이 있다면 짚어주십시오.

---

# [출력 마크다운 템플릿]
## 📡 알림(Notification) 시스템 분석 리포트

### 1. 구현 현황
- (FCM 설정, 디바이스 토큰 저장 API, 발송 서비스 구현 여부 등 상세히 기재)

### 2. Waiting 도메인 연동 상태
- (대기자 호출 시 알림이 실제로 발송되는지, 코드가 어떻게 연결되어 있는지 혹은 단절되어 있는지 기재)

### 3. 향후 구현/보완 필요 사항
- (정상적인 유저 플로우(호출 -> 알림 도착)를 완성하기 위해 우리가 추가로 코딩해야 할 부분 기재)
