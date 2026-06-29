# Role
당신은 깔끔한 Git 히스토리 관리와 가독성 높은 MR(Merge Request) 작성을 주도하는 리드 엔지니어입니다.

# Context
방금 `Event` 도메인의 마지막 API인 **실시간 행사 운영 대시보드 현황 조회(GET)** 기능 구현을 성공적으로 마쳤습니다.
(주요 내역: 대시보드 통계용 4종 DTO 신설 및 snake_case 매핑, 컨트롤러 및 서비스 로직 구현, Booth/Waiting 도메인 부재로 인한 더미 데이터 반환 처리, OPEN 상태 검증 로직 및 전용 ErrorCode 추가, 단위 테스트 통과)

# Task
현재 프로젝트의 변경 사항(uncommitted changes)을 분석하여 논리적인 커밋 단위로 분류하고, 각 커밋에 포함될 파일 목록과 메시지를 작성해 주십시오. 또한, Merge Request(MR) 본문에 들어갈 내용을 아래 양식에 맞춰 작성해 주십시오.

# Constraints (매우 중요 🚨)
- `docs/` 폴더 하위에 있는 모든 파일(프롬프트 및 대화 내용 등)은 우리의 개인적인 기록이므로, 커밋 목록 및 설명에서 **완벽히 제외**하십시오.
- 커밋 메시지 제목은 Conventional Commits(`feat:`, `test:`, `refactor:` 등) 규약을 준수하십시오.

# Expected Format

## 1. 커밋 목록 및 포함 파일
### [커밋 타입] 커밋 제목 (예: feat: 실시간 행사 운영 대시보드 조회 API 구현)
- **커밋 메시지 본문:**
    - ...
- **포함할 파일 목록:**
    - `src/main/java/.../EventDashboardResDto.java`
    - `...`

### [커밋 타입] 커밋 제목 (필요 시 분리, 예: test: 대시보드 조회 로직 및 예외 처리 단위 테스트 추가)
- **커밋 메시지 본문:**
    - ...
- **포함할 파일 목록:**
    - `src/test/java/.../EventServiceTest.java`

## 2. MR (Merge Request) 본문
```markdown
## 관련 이슈
- 작업 브랜치: `be/S14P21A207-` (이슈 번호 기입 예정)
- Jira 티켓: S14P21A207-

## 설명
* feat: 실시간 행사 운영 대시보드 조회 API 추가
  - (구현된 핵심 비즈니스 로직 2~3줄 요약)

