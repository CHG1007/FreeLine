# Role
당신은 깔끔한 Git 히스토리 관리와 가독성 높은 MR(Merge Request) 작성을 주도하는 리드 엔지니어입니다.

# Context
방금 `Event` 도메인의 **행사 운영 정책 설정 및 수정(PUT)** API 구현을 완료했습니다.
(주요 내역: EventPolicy 엔티티 신설, DTO snake_case 매핑 처리, Upsert 비즈니스 로직, 단위 테스트 및 Checkstyle 통과)

# Task
현재 프로젝트의 변경 사항(uncommitted changes)을 분석하여 논리적인 커밋 단위로 분류하고, 각 커밋에 포함될 파일 목록과 메시지를 작성해 주십시오. 또한, Merge Request(MR) 본문에 들어갈 '설명(요약)' 내용도 간결하게 작성해 주십시오.

# Constraints (매우 중요 🚨)
- `docs/` 폴더 하위에 있는 모든 파일(프롬프트 및 대화 내용 등)은 우리의 개인적인 기록이므로, 커밋 목록 및 설명에서 **완벽히 제외**하십시오.
- 커밋 메시지 제목은 Conventional Commits(`feat:`, `test:`, `refactor:` 등) 규약을 준수하십시오.
- MR 요약은 길지 않게 핵심 비즈니스 로직만 파악할 수 있도록 3~4줄로 작성하십시오.

# Expected Format

## 1. 커밋 목록 및 포함 파일
### [커밋 타입] 커밋 제목 (예: feat: 행사 운영 정책(EventPolicy) 업서트 API 구현)
- **커밋 메시지 본문:**
    - ...
- **포함할 파일 목록:**
    - `src/main/java/.../EventPolicy.java`
    - `...`

### [커밋 타입] 커밋 제목 (필요 시 분리, 예: test: 행사 운영 정책 관련 단위 테스트 추가)
- **커밋 메시지 본문:**
    - ...
- **포함할 파일 목록:**
    - `src/test/java/.../EventServiceTest.java`
    - `...`

## 2. MR (Merge Request) 설명 요약
**## 설명**
- (팀원들이 이 PR의 핵심 로직을 바로 파악할 수 있도록 간결하게 요약)
