# FreeLine 포트폴리오 분석 문서 작성 결과 보고서

## 1. 작업 개요

`docs/prompt1.md`의 지시에 따라 FreeLine / 줄서잇 저장소를 코드와 설정 파일 중심으로 분석하고, 포트폴리오 웹사이트에 추가할 수 있는 Markdown 자료를 작성했다.

이번 작업은 소스 코드 수정이 아니라 포트폴리오 분석 문서 작성 작업으로 수행했다. 실제 애플리케이션, DB, Docker Compose, 외부 API는 실행하지 않았고, 기존 `docs/prompt`, `docs/answer`, 이전 AI 산출물은 구현 근거로 사용하지 않았다.

## 2. 생성한 문서

다음 12개 파일을 `docs/portfolio/freeline` 폴더에 생성했다.

- `project-summary.md`: 프로젝트 한 줄 소개, 목적, 사용자, 핵심 기능, 기술 스택, 포트폴리오 문구, 과장 금지 표현 정리
- `architecture.md`: 전체 시스템 아키텍처, 프론트/백엔드/DB/Redis/RabbitMQ/SSE/FCM/인프라 구조 정리
- `domain-flow.md`: 방문자, 부스 운영자, 행사 운영자 흐름과 대기 상태 전이 정리
- `contribution.md`: 포트폴리오에 강조 가능한 구현 포인트와 실제 담당 확인이 필요한 영역 분리
- `troubleshooting.md`: 대기열 중복, 상태 전이, SSE 전달, QR 중복 스캔, 지도 좌표 문제 중심 트러블슈팅 후보 정리
- `tech-stack.md`: Backend, Database, Redis/RabbitMQ/SSE, FCM, QR, Frontend, Infra, Test 기술 스택별 설명
- `interview-points.md`: 예상 면접 질문과 답변 초안, 코드 근거, 과장 금지 표현 정리
- `assets-needed.md`: 포트폴리오에 필요한 화면 캡처, 다이어그램, ERD, demo 자료 목록 정리
- `portfolio-web-input.md`: Google AI Studio에 붙여넣을 수 있는 상세 페이지용 통합 문서
- `project-data-snippet.md`: `src/data/projects.ts`에 추가할 수 있는 TypeScript 객체 초안
- `google-ai-studio-update-prompt.md`: 포트폴리오 웹사이트 수정용 Google AI Studio 프롬프트
- `sensitive-check.md`: 공개 전 민감정보와 과장 표현 점검표

## 3. 분석 기준

주요 근거로 확인한 파일과 영역은 다음과 같다.

- 백엔드: `be/Freeline/src/main/java/com/freeline/domain/*`
- 설정: `be/Freeline/build.gradle`, `be/Freeline/src/main/resources/application.yml`, `ddl.sql`
- 테스트: `be/Freeline/src/test/java`
- 방문자 앱: `fe/freeline-user`
- 부스 운영자 웹: `fe/freeline-booth`
- 행사 운영자 웹: `fe/freeline-super`
- 인프라: `infra/backend`, `infra/frontend`, `infra/nginx`, `infra/monitoring`, `infra/hadoop`, `infra/loadtest`

## 4. 핵심 확인 결과

코드상 FreeLine은 Spring Boot 백엔드, Expo React Native 방문자 앱, Next.js 부스 운영자 웹, Next.js 행사 운영자 웹으로 구성되어 있다.

대기열 원장은 Redis가 아니라 PostgreSQL의 `booth_waiting` 테이블 중심으로 구현되어 있다. Redis는 인증 토큰/이메일 인증, QR 스캔 중복 방지 lock, QR 재발급 cooldown, 부스 운영자 SSE 이벤트 pub/sub에 사용된다.

대기 상태 enum은 `WAITING`, `CALLED`, `REGISTERED`, `ENTERED`, `EXITED`, `EXPIRED`, `CANCELED`로 확인했다. 초기 기억에 있던 `READY`는 대기 상태로는 확인되지 않았고, `CANCELLED`가 아니라 `CANCELED`가 실제 코드 명칭이다.

실시간 구조는 WebSocket이 아니라 SSE 중심이다. 대기 상태 변경 이벤트는 RabbitMQ로 발행되고, SSE 소비자와 FCM 소비자가 각각 부스 운영자 화면 갱신과 방문자 푸시 알림으로 처리한다. SSE 이벤트는 Redis pub/sub를 통해 서버 인스턴스 간 broadcast 구조를 보완한다.

QR은 방문자 식별 자체보다는 호출된 방문자의 도착 확인 단계에 사용된다. QR payload는 prefix, purpose, version, boothId, qrKey로 구성되고, 서버에서 활성 QR과 `CALLED` 상태 대기를 함께 검증한 뒤 `REGISTERED`로 전환한다.

## 5. 확인 필요 또는 TODO로 남긴 사항

다음 항목은 코드만으로 확정할 수 없어 문서에 TODO 또는 확인 필요로 남겼다.

- 실제 개발 기간: `TODO_FREELINE_PERIOD`
- 팀 규모: `TODO_TEAM_SIZE`
- 사용자 본인의 담당 영역: `TODO_USER_ROLE`
- 개인 담당 PR/commit 범위: `TODO_USER_COMMIT_RANGE`
- 공개 가능한 GitHub URL과 demo URL
- 성능 수치, 부하 테스트 결과, 운영 지표: `TODO_METRIC`
- 실제 화면 캡처와 민감정보 마스킹 완료 여부

## 6. 포트폴리오 작성 시 주의할 표현

다음 표현은 문서에서 과장 금지 또는 주의 표현으로 정리했다.

- "Redis 기반 대기열"이라고 쓰지 말 것. 대기열 저장은 PostgreSQL 중심이다.
- "WebSocket 실시간 처리"라고 쓰지 말 것. 코드상 SSE가 확인된다.
- 대기 상태를 `READY`라고 쓰지 말 것. 실제 상태명은 `REGISTERED`다.
- `CANCELLED` 대신 실제 enum인 `CANCELED`를 기준으로 설명할 것.
- 대기 등록 순번 동시성을 완전히 보장한다고 말하지 말 것. 명시적 DB lock 또는 unique constraint는 확인되지 않았다.
- 행사 운영 대시보드의 일부 집계값은 임시값 주석이 있으므로 실제 운영 지표처럼 쓰지 말 것.

## 7. 실행하지 않은 항목

프롬프트 지시에 따라 다음은 실행하지 않았다.

- 애플리케이션 실행
- DB 실행
- Docker Compose 실행
- 외부 API 호출
- 테스트 실행

분석은 정적 코드, 설정 파일, 프론트엔드 API 호출부, 인프라 파일, 테스트 코드 조회만으로 수행했다.

## 8. 최종 결과

FreeLine 프로젝트를 포트폴리오 웹사이트에 두 번째 대표 프로젝트로 추가하기 위한 자료 작성이 완료되었다. 작성된 문서는 Google AI Studio에 바로 전달할 수 있는 통합 입력 문서와 수정 프롬프트를 포함하며, 실제 구현 근거와 확인 필요 항목을 분리해 공개 포트폴리오에서 과장 위험을 줄이도록 구성했다.
