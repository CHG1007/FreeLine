# Google AI Studio용 포트폴리오 수정 프롬프트

아래 내용을 내 기존 포트폴리오 웹사이트에 반영해 주세요.

## 작업 목표

Projects 섹션에 두 번째 대표 프로젝트로 `FreeLine / 줄서잇`을 추가하고, 프로젝트 상세 페이지를 생성하거나 기존 프로젝트 상세 템플릿에 맞춰 추가해 주세요. 기존 대표 프로젝트인 MoM과 시각적으로 같은 품질을 유지하되, FreeLine은 "현장 대기열 관리", "상태 전이", "QR 도착 확인", "SSE/FCM 실시간 알림", "부스 지도와 혼잡도"가 강점으로 보이게 구성해 주세요.

## 프로젝트 기본 정보

- 제목: FreeLine, 줄서잇
- 부제: 스마트 축제 대기열 관리 서비스
- 한 줄 소개: 축제·박람회 현장에서 방문자가 모바일로 부스 대기열에 등록하고, 부스 운영자가 호출·QR 도착 확인·입장 상태를 실시간으로 관리할 수 있도록 만든 서비스
- 기간: TODO_FREELINE_PERIOD
- 팀 규모: TODO_TEAM_SIZE
- 내 역할: TODO_USER_ROLE
- GitHub: TODO_GITHUB_URL
- Demo: TODO_DEMO_URL

## 카드용 문구

카드 설명 후보:

"축제 현장의 물리 대기줄을 모바일 대기열과 QR 도착 확인으로 전환한 서비스입니다. Spring Boot 기반 대기 상태 전이와 RabbitMQ/SSE/FCM 알림 구조를 통해 방문자 앱, 부스 운영자 웹, 행사 운영자 웹을 연결했습니다."

태그:

- Java
- Spring Boot
- PostgreSQL
- Redis
- RabbitMQ
- SSE
- FCM
- QR
- React Native
- Next.js

## 상세 페이지 섹션 구성

### 1. Overview

FreeLine은 축제·박람회 현장의 부스 대기열을 모바일 중심으로 관리하기 위한 서비스입니다. 방문자는 모바일 앱에서 부스를 조회하고 대기열에 등록하며, 부스 운영자는 호출·도착 확인·입장 상태를 운영자 웹에서 처리합니다. 행사 운영자는 행사와 부스, 지도, 엔트리 코드, 리포트를 관리합니다.

### 2. Problem

- 현장 방문자는 긴 물리 대기줄에 묶여 다른 부스를 자유롭게 이용하기 어렵습니다.
- 부스 운영자는 호출 대상과 도착 확인 사용자를 수기로 관리해야 합니다.
- 행사 운영자는 부스 위치와 혼잡도를 한 화면에서 파악하기 어렵습니다.

### 3. Solution

- 모바일 대기 등록과 내 대기 현황 화면
- 부스 운영자 호출/입장/취소 대시보드
- QR 스캔 기반 도착 확인
- RabbitMQ, Redis, SSE, FCM 기반 실시간 상태 전달
- 지도 이미지 위 부스 위치와 대기 인원 표시

### 4. Architecture

다이어그램 자리:

`/assets/freeline/diagrams/system-architecture.png`

설명:

"방문자 앱, 부스 운영자 웹, 행사 운영자 웹이 Spring Boot API 서버와 통신합니다. 백엔드는 PostgreSQL에 대기열 원장을 저장하고, Redis를 인증·QR lock·SSE pub/sub에 사용합니다. 대기 상태 변경은 RabbitMQ 이벤트로 발행되어 부스 운영자 SSE 갱신과 방문자 FCM 알림으로 분기됩니다."

### 5. Waiting Domain Flow

다이어그램 자리:

`/assets/freeline/diagrams/waiting-state-flow.png`

상태:

- `WAITING`: 대기 등록
- `CALLED`: 운영자 호출
- `REGISTERED`: QR 스캔으로 도착 확인
- `ENTERED`: 입장/체험 중
- `EXITED`: 이용 종료
- `EXPIRED`: 호출 만료
- `CANCELED`: 취소

주의: `READY` 상태로 쓰지 마세요. 실제 코드 상태명은 `REGISTERED`입니다.

### 6. Key Backend Features

- 동일 부스 중복 대기 방지
- 1인 최대 3개 활성 대기 제한
- 부스/행사 정책 기반 호출 가능 수, 호출 유효 시간, 최대 대기 수
- QR payload 검증과 Redis scan lock
- RabbitMQ 기반 대기 상태 변경 이벤트 분배
- SSE 기반 부스 운영자 실시간 대시보드
- FCM 호출/리마인더/만료 알림
- 지도 좌표 ratio 기반 부스 영역 관리

### 7. My Contribution

TODO_USER_ROLE

주의: 사용자의 실제 담당 범위가 확인되지 않았으므로 아래 문장을 그대로 단정하지 말고, 사용자가 채운 담당 영역에 맞춰 선택적으로 사용하세요.

후보 문장:

- "대기 등록, 호출, QR 도착 확인, 입장, 퇴장으로 이어지는 상태 전이 API를 구현했습니다."
- "QR 스캔 중복 요청을 Redis TTL lock으로 방어하고, 호출 유효 시간이 지난 대기를 만료 처리하도록 설계했습니다."
- "RabbitMQ 이벤트를 SSE와 FCM으로 분기해 운영자 화면 갱신과 방문자 푸시 알림을 연결했습니다."
- "행사 지도 위 부스 영역을 비율 좌표로 저장해 다양한 화면 크기에서도 위치가 유지되도록 구현했습니다."

### 8. Troubleshooting

#### 대기 중복 등록 방지

동일 부스 중복 대기, 1인 최대 3개 활성 대기, 부스별 최대 대기 수를 서비스 레벨에서 검증했습니다.

#### QR 중복 스캔 방지

같은 booth/visitor의 QR 스캔 요청을 Redis `setIfAbsent` TTL lock으로 제한했습니다.

#### SSE 멀티 인스턴스 전달

SSE emitter가 서버 메모리에 저장되는 한계를 Redis pub/sub로 보완해 인스턴스 간 이벤트 전달을 구성했습니다.

### 9. Visual Assets

사용할 이미지 자리:

- `/assets/freeline/screenshots/freeline-main.png`
- `/assets/freeline/screenshots/visitor-waiting-register.png`
- `/assets/freeline/screenshots/event-map.png`
- `/assets/freeline/screenshots/booth-manager-queue.png`
- `/assets/freeline/screenshots/qr-checkin.png`
- `/assets/freeline/diagrams/realtime-notification-flow.png`

이미지가 아직 없으면 placeholder를 만들되, 실제 화면 캡처가 들어갈 수 있도록 alt text와 caption을 남겨 주세요.

### 10. Interview Points

- "대기 상태 전이를 어떻게 설계했는가?"
- "Redis는 어디에 사용했는가?"
- "SSE와 FCM은 각각 어떤 역할인가?"
- "QR은 방문자 식별인가, 도착 확인인가?"
- "대기 순번 동시성의 한계와 보완 방향은 무엇인가?"

## 구현 시 주의 사항

- FreeLine을 MoM과 별개의 두 번째 대표 프로젝트로 보여주세요.
- 기술 키워드는 코드상 확인된 범위에서만 사용하세요.
- Redis를 "대기열 저장소"라고 쓰지 마세요. 대기열 원장은 PostgreSQL입니다.
- WebSocket을 사용했다고 쓰지 마세요. 코드상 SSE가 확인됩니다.
- `READY` 상태라고 쓰지 마세요. 실제 상태명은 `REGISTERED`입니다.
- `CANCELLED`가 아니라 실제 enum은 `CANCELED`입니다.
- 성능 수치나 사용자 수는 TODO_METRIC으로 남기고 임의로 만들지 마세요.
- 관리자 이메일, 엔트리 코드, QR key, 토큰, 서버 IP, secret은 화면이나 문구에 노출하지 마세요.

## projects.ts 객체 초안

```ts
export const freelineProject = {
  slug: "freeline",
  title: "FreeLine, 줄서잇",
  subtitle: "스마트 축제 대기열 관리 서비스",
  summary:
    "축제·박람회 현장에서 방문자가 모바일로 부스 대기열에 등록하고, 운영자가 호출·QR 도착 확인·입장 상태를 실시간으로 관리할 수 있도록 돕는 대기열 관리 플랫폼입니다.",
  period: "TODO_FREELINE_PERIOD",
  teamSize: "TODO_TEAM_SIZE",
  role: "TODO_USER_ROLE",
  status: "featured",
  accentColor: "TODO_FREELINE_COLOR",
  thumbnail: "/assets/freeline/screenshots/freeline-main.png",
  tags: ["Java", "Spring Boot", "PostgreSQL", "Redis", "RabbitMQ", "SSE", "FCM", "QR", "React Native", "Next.js"],
  links: {
    github: "TODO_GITHUB_URL",
    demo: "TODO_DEMO_URL",
    detail: "/projects/freeline"
  }
};
```
