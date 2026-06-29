# FreeLine 포트폴리오 상세 페이지 입력 문서

## 1. 프로젝트 한 줄 소개

FreeLine은 축제·박람회 현장에서 방문자가 모바일로 부스 대기열에 등록하고, 운영자가 호출·도착 확인·입장 상태를 실시간으로 관리할 수 있도록 만든 스마트 대기열 관리 서비스입니다.

## 2. 프로젝트 개요

- 프로젝트명: FreeLine / 줄서잇
- 성격: SSAFY 특화 프로젝트
- 도메인: 축제·박람회·전시 현장 부스 대기열 관리
- 사용자: 방문자, 부스 운영자, 행사 운영자
- 개발 기간: TODO_FREELINE_PERIOD
- 팀 규모: TODO_TEAM_SIZE
- 내 역할: TODO_USER_ROLE

코드상 확인된 구성은 Spring Boot 백엔드, Expo React Native 방문자 앱, Next.js 부스 운영자 웹, Next.js 행사 운영자 웹입니다. PostgreSQL을 대기열 원장으로 사용하고, Redis, RabbitMQ, SSE, FCM을 조합해 QR 도착 확인과 운영자 실시간 대기열 갱신을 처리합니다.

## 3. 문제 정의

축제나 박람회 현장에서는 인기 부스 앞에 물리 대기줄이 길게 생기고, 방문자는 자신의 순번이나 호출 상태를 계속 확인하기 어렵습니다. 부스 운영자는 수기로 대기자 호출, 도착 확인, 입장 처리를 해야 하고, 행사 운영자는 전체 부스 위치와 혼잡도를 한눈에 파악하기 어렵습니다.

FreeLine은 이 문제를 모바일 대기 등록, QR 도착 확인, 부스 운영자 실시간 대시보드, 행사장 지도 기반 부스 현황으로 해결하려는 서비스입니다.

## 4. 사용자 역할

- 방문자: 엔트리 코드 인증, 부스 조회, 대기 등록, 내 대기 현황 확인, 호출 후 QR 스캔, 취소/퇴장 처리
- 부스 운영자: 대기열 조회, 다음 대기자 호출, 도착 확인 사용자 입장 처리, 취소/이용 종료 처리, SSE 실시간 갱신
- 행사 운영자: 행사 생성/수정, 부스 등록/수정, 부스 관리자 계정 관리, 엔트리 코드 발급, 지도 업로드와 부스 영역 매핑, 리포트 확인

## 5. 핵심 기능

- 대기 등록과 중복 방지: 동일 부스 중복 대기 방지, 1인 최대 3개 활성 대기 제한, 부스별 최대 대기 수 제한
- 상태 전이: `WAITING → CALLED → REGISTERED → ENTERED → EXITED`, 예외 `EXPIRED`, `CANCELED`
- QR 도착 확인: 호출된 방문자가 활성 부스 QR을 스캔하면 `REGISTERED` 상태로 전환
- 실시간 운영자 화면: 대기 상태 변경 이벤트를 RabbitMQ, Redis pub/sub, SSE로 부스 운영자 화면에 전달
- FCM 알림: 호출, QR 체크 리마인더, 만료, 퇴장 필요 알림
- 부스 지도: 지도 이미지 위 부스 영역을 비율 좌표로 저장하고 대기 인원과 예상 대기 시간을 표시
- 행사/부스 관리: 행사 운영 정책, 부스 정책, CSV 부스 등록, 부스 관리자 계정 생성

## 6. 전체 아키텍처 요약

방문자 앱, 부스 운영자 웹, 행사 운영자 웹이 Spring Boot API 서버와 통신합니다. 백엔드는 PostgreSQL에 행사·부스·방문자·대기·QR·지도 데이터를 저장합니다. Redis는 인증 토큰, QR lock/cooldown, SSE pub/sub에 사용됩니다. 대기 상태 변경 이벤트는 RabbitMQ exchange로 발행되고, SSE consumer와 FCM consumer가 각각 운영자 화면 갱신과 방문자 알림으로 처리합니다.

## 7. 핵심 도메인 흐름

1. 방문자가 엔트리 코드로 인증한다.
2. 부스 목록 또는 지도에서 부스를 선택하고 대기 등록을 요청한다.
3. 서버는 중복 대기, 활성 대기 수, 부스별 대기 제한을 검증하고 `WAITING`을 저장한다.
4. 부스 운영자가 다음 대기자를 호출하면 `CALLED`가 되고 FCM 알림이 발송된다.
5. 방문자가 부스 QR을 스캔하면 서버가 QR payload와 호출 상태를 검증한 뒤 `REGISTERED`로 바꾼다.
6. 운영자가 입장 처리하면 `ENTERED`, 이용 종료 시 `EXITED`가 된다.
7. 호출 시간이 지나면 `EXPIRED`, 취소하면 `CANCELED`가 된다.

## 8. 내가 기여한 부분

TODO_USER_ROLE

아래 후보 중 실제 담당한 항목만 선택해 포트폴리오에 반영하세요.

- 대기열 상태 전이 API 설계 및 구현
- QR 기반 도착 확인 로직 구현
- RabbitMQ 이벤트 발행/소비 및 SSE 실시간 갱신 구현
- FCM 알림과 리마인더 처리 구현
- Redis 기반 QR 중복 스캔 방어 구현
- 부스 지도/혼잡도/예상 대기 시간 구현
- 행사/부스/관리자 권한 관리 구현
- 테스트 코드와 예외 처리 보강
- Docker Compose, Jenkins, Nginx, Monitoring 인프라 구성

## 9. 핵심 기술 구현

### 대기열 상태 전이

`WaitingStatus` enum으로 상태를 명시하고, 서비스 메서드별로 허용 상태를 검증했습니다. 예를 들어 입장 처리는 `REGISTERED` 상태에서만 가능하며, 취소나 퇴장도 상태별로 제한합니다.

### QR 도착 확인

QR payload는 `FREELINE|FRONT_QUEUE_ARRIVAL|v1|boothId|qrKey` 형식입니다. 서버는 payload 구조, prefix, purpose, version, 활성 QR, 호출된 대기 존재 여부, 호출 만료 시간을 모두 확인한 뒤 `CALLED`를 `REGISTERED`로 바꿉니다.

### 실시간 대기열

대기 상태 변경은 도메인 이벤트로 감지되어 RabbitMQ로 발행됩니다. SSE consumer가 이벤트를 운영자 화면용 payload로 변환하고 Redis pub/sub를 통해 각 서버 인스턴스의 SSE emitter로 전달합니다.

### FCM 알림

방문자 앱의 FCM token을 저장하고, 호출·만료·퇴장 필요 상황에서 알림을 발송합니다. 호출 후 QR 체크 리마인더와 입장 후 퇴장 리마인더는 RabbitMQ delay queue로 예약합니다.

### 지도와 혼잡도

행사 지도 이미지를 저장하고 부스 영역을 비율 좌표로 관리합니다. 방문자 지도 응답에는 부스별 대기 인원과 예상 대기 시간이 포함됩니다.

## 10. 트러블슈팅 3개

### 중복 대기와 최대 대기 제한

동일 부스 중복 대기와 1인 과다 예약을 방지하기 위해 활성 상태 목록을 기준으로 exists/count 검증을 수행했습니다. 단, 순번 동시성은 명시적 lock이 확인되지 않으므로 추가 보완 후보로 남겨둘 수 있습니다.

### QR 스캔 중복 요청

모바일 네트워크 재시도나 중복 클릭으로 같은 QR 스캔이 반복될 수 있어 Redis `setIfAbsent` 기반 TTL lock을 적용했습니다. 스캔 처리가 끝나면 lock key를 삭제합니다.

### SSE 멀티 인스턴스 전달

SSE emitter는 서버 인스턴스 메모리에 저장되므로, RabbitMQ 이벤트 소비 인스턴스와 SSE 연결 인스턴스가 다를 수 있습니다. Redis pub/sub를 추가해 각 인스턴스가 부스별 이벤트를 받아 자기 emitter에 broadcast하도록 구성했습니다.

## 11. 기술 스택

- Backend: Java 21, Spring Boot 4, Spring MVC, Spring Security, Spring Data JPA
- Database: PostgreSQL
- Cache/Queue/Realtime: Redis, RabbitMQ, SSE
- Notification: Firebase Admin SDK, FCM
- QR/Identity: 자체 QR payload, 엔트리 코드, JWT
- Frontend: Expo React Native, Next.js
- Infra/DevOps: Docker Compose, Nginx, Jenkins, Prometheus, Grafana, Hadoop/Hive/Flume, k6
- Test/Documentation: JUnit, Mockito, Testcontainers, Springdoc OpenAPI

## 12. 시각 자료/이미지 자리 표시자

- 대표 화면: `/assets/freeline/screenshots/freeline-main.png`
- 방문자 대기 등록: `/assets/freeline/screenshots/visitor-waiting-register.png`
- 행사장 지도: `/assets/freeline/screenshots/event-map.png`
- 부스 운영자 대기열: `/assets/freeline/screenshots/booth-manager-queue.png`
- QR 도착 확인: `/assets/freeline/screenshots/qr-checkin.png`
- 시스템 아키텍처: `/assets/freeline/diagrams/system-architecture.png`
- 대기 상태 전이: `/assets/freeline/diagrams/waiting-state-flow.png`
- 실시간 알림 구조: `/assets/freeline/diagrams/realtime-notification-flow.png`

## 13. 포트폴리오 카드용 짧은 문구

- "축제 현장의 물리 대기줄을 모바일 대기열과 QR 도착 확인으로 전환한 서비스"
- "Spring Boot 기반 대기 상태 전이, RabbitMQ/SSE/FCM 실시간 알림 구조 구현"
- "방문자 앱, 부스 운영자 웹, 행사 운영자 웹을 연결한 현장 운영 플랫폼"

## 14. 면접에서 강조할 포인트

- 상태 전이를 enum과 service validation으로 명시한 점
- QR을 방문자 식별이 아니라 호출 후 도착 확인 단계로 사용한 점
- Redis를 대기열 원장이 아니라 lock, 인증, pub/sub로 목적별 사용한 점
- RabbitMQ를 통해 SSE와 FCM 처리를 분리한 점
- 대기 순번 동시성은 현재 구현의 한계와 보완 방향까지 설명할 수 있는 점

## 15. 공개 시 조심할 표현

- Redis 기반 대기열이라고 쓰지 말 것. 대기열 저장은 PostgreSQL 중심이다.
- `READY` 상태라고 쓰지 말 것. 실제 상태명은 `REGISTERED`다.
- `CANCELLED`가 아니라 실제 enum은 `CANCELED`다.
- 대기 등록 순번 동시성을 완전히 보장한다고 쓰지 말 것.
- 행사 운영 대시보드의 임시 집계값을 실제 운영 성과로 쓰지 말 것.
- 실제 성능 수치가 없으면 TODO_METRIC으로 남길 것.
