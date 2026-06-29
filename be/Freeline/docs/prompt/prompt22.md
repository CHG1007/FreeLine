# Role
당신은 깔끔한 Git 히스토리 관리와 가독성 높은 MR(Merge Request) 작성을 주도하는 리드 엔지니어입니다.

# Context
방금 `Queue(Waiting)` 도메인의 **1차 그룹 API (대기 등록, 내 대기 목록 조회, 예상 시간 조회)** 구현 및 **비즈니스 정책 고도화(동일 부스 중복 대기 차단, 앞큐 포함 실제 순번 계산)** 작업을 성공적으로 마쳤습니다.
(주요 내역: WaitingController/Service 신설, BoothWaiting/BoothPolicy 연관관계 활용, VisitorQueueStatus 등 Enum 확장, 정밀한 count/exists 쿼리 추가, 단위 테스트 통과)

# Task
현재 프로젝트의 변경 사항(uncommitted changes)을 분석하여 논리적인 커밋 단위로 분류하고, 각 커밋에 포함될 파일 목록과 메시지를 작성해 주십시오. 또한, Merge Request(MR) 본문에 들어갈 내용을 아래 양식에 맞춰 작성해 주십시오.

# Constraints (매우 중요 🚨)
- `docs/` 폴더 하위에 있는 모든 파일(프롬프트 및 대화 내용 등)은 우리의 개인적인 기록이므로, 커밋 목록 및 설명에서 **완벽히 제외**하십시오.
- 커밋 메시지 제목은 Conventional Commits(`feat:`, `refactor:`, `test:` 등) 규약을 준수하십시오.
- MR 요약은 길지 않게 핵심 비즈니스 로직(특히 추가된 정책 2가지)을 잘 파악할 수 있도록 3~4줄로 작성하십시오.

# Expected Format

## 1. 커밋 목록 및 포함 파일
### [커밋 타입] 커밋 제목 (예: feat: 대기 등록, 상태 조회, 예상 시간 조회 API 구현)
- **커밋 메시지 본문:**
    - ...
- **포함할 파일 목록:**
    - `src/main/java/.../WaitingController.java`
    - `...`

### [커밋 타입] 커밋 제목 (필요 시 분리, 예: refactor: 동일 부스 중복 대기 차단 및 my_rank 정밀 계산 로직 반영)
- **커밋 메시지 본문:**
    - ...
- **포함할 파일 목록:**
    - `src/main/java/.../WaitingService.java`
    - `...`

## 2. MR (Merge Request) 본문
아래 양식 참고하되 간단히 작성
```markdown
## 관련 이슈
- 작업 브랜치: `be/S14P21A207-` (이슈 번호 기입 예정)
- Jira 티켓: S14P21A207-

## 설명
* feat: 대기열(Queue) 그룹 1 API 및 핵심 정책 구현
  - (구현된 핵심 비즈니스 로직 및 정책 2~3줄 요약)

## 변경 유형
- [x] 신규 기능 추가
- [x] 버그 수정 / 로직 개선 (Refactoring)

## 확인 사항
- [x] 로컬 환경에서 빌드 및 테스트를 통과했나요?
- [x] 본인의 코드를 직접 리뷰했나요?

## 리뷰어 참고 사항
- (활성 대기 상태 기준, my_rank 계산 방식 등 리뷰어가 참고해야 할 특이사항 작성)
