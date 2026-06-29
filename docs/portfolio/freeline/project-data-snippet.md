# projects.ts 추가용 FreeLine 데이터 초안

```ts
export const freelineProject = {
  slug: "freeline",
  title: "FreeLine, 줄서잇",
  subtitle: "스마트 축제 대기열 관리 서비스",
  summary:
    "축제·박람회 현장에서 방문자가 모바일로 부스 대기열에 등록하고, 부스 운영자가 호출·QR 도착 확인·입장 상태를 실시간으로 관리할 수 있도록 돕는 대기열 관리 플랫폼입니다.",
  period: "TODO_FREELINE_PERIOD",
  teamSize: "TODO_TEAM_SIZE",
  role: "TODO_USER_ROLE",
  status: "featured",
  accentColor: "TODO_FREELINE_COLOR",
  thumbnail: "/assets/freeline/screenshots/freeline-main.png",
  tags: [
    "Java",
    "Spring Boot",
    "PostgreSQL",
    "Redis",
    "RabbitMQ",
    "SSE",
    "FCM",
    "QR",
    "React Native",
    "Next.js"
  ],
  highlights: [
    "동일 부스 중복 대기와 1인 최대 3개 활성 대기 제한을 적용한 대기열 API",
    "QR 스캔으로 호출 사용자의 도착 확인 상태를 전환하는 대기 상태 전이 구조",
    "RabbitMQ, Redis pub/sub, SSE, FCM을 조합한 운영자 실시간 갱신과 방문자 알림 구조"
  ],
  links: {
    github: "TODO_GITHUB_URL",
    demo: "TODO_DEMO_URL",
    detail: "/projects/freeline"
  },
  images: {
    main: "/assets/freeline/screenshots/freeline-main.png",
    map: "/assets/freeline/screenshots/event-map.png",
    boothManager: "/assets/freeline/screenshots/booth-manager-queue.png",
    qrCheckin: "/assets/freeline/screenshots/qr-checkin.png",
    architecture: "/assets/freeline/diagrams/system-architecture.png",
    stateFlow: "/assets/freeline/diagrams/waiting-state-flow.png"
  },
  caution:
    "Redis는 대기열 원장이 아니라 인증, QR lock/cooldown, SSE pub/sub에 사용됩니다. 실제 담당 범위와 성능 수치는 TODO_USER_ROLE, TODO_METRIC으로 확인 후 반영하세요."
} as const;
```

## TODO 채움 가이드

- `period`: 실제 개발 기간 확인 후 입력
- `teamSize`: 실제 팀 규모 확인 후 입력
- `role`: 본인 담당 기능만 입력
- `accentColor`: 현재 포트폴리오 디자인 시스템에 맞춰 선택
- `github`: 공개 가능한 저장소 URL만 입력
- `demo`: 공개 가능한 시연 URL 또는 영상 URL만 입력
- `thumbnail`: 실제 캡처 이미지 준비 후 경로 유지 또는 변경
