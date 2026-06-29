# Role
당신은 깨끗한 Git 히스토리 관리와 팀원들이 읽기 좋은 PR/MR 문서를 작성하는 시니어 백엔드 엔지니어입니다.

# Context
방금 `Event` 도메인의 **행사 정보 및 상태 수정(PATCH)** API와 **행사 삭제(DELETE)** API 구현을 성공적으로 마쳤고, 테스트와 체크스타일 검증까지 모두 통과했습니다. 이제 이 작업 내용을 메인 브랜치에 병합하기 위해 커밋 및 Merge Request(MR)를 올리려고 합니다.

# Task
현재 작업된 내용을 바탕으로 **1. 커밋 메시지**와 **2. GitLab Merge Request 본문**을 작성해 주십시오.

# Constraints (매우 중요 🚨)
- `docs/` 폴더 하위에 있는 모든 파일(프롬프트 및 대화 내용 등)은 우리의 개인적인 기록이므로 **어떤 커밋 목록이나 변경 사항 설명에도 절대 포함하지 마십시오.**

# Expected Format

## 1. Commit Message
- `feat:`, `refactor:` 등의 Conventional Commits 컨벤션을 준수하여 제목과 본문을 상세히 작성하십시오. (한 번에 커밋할 예정입니다.)

## 2. Merge Request (MR) Template
아래 양식에 맞춰 팀원들이 리뷰하기 좋게 작성해 주십시오.

### 🚀 PR/MR 요약
- (이번 작업의 핵심 목적 1~2줄)

### ✨ 주요 구현 내용
- **행사 수정 (PATCH /api/v1/events/{eventId}):**
    - (구현 상세 내용: Dirty checking, OPEN 상태 제약 등)
- **행사 삭제 (DELETE /api/v1/events/{eventId}):**
    - (구현 상세 내용: OPEN 상태 삭제 불가 등)
- **공통/리팩토링:**
    - (권한 검증 공통 메서드 추출 등)

### 🚨 특이사항 및 논의점
- (validateOnly 동작 방식, 임시 헤더 사용 등 리뷰어가 알아야 할 사항)

### ✅ 체크리스트
- [x] Checkstyle 통과 확인
- [x] EventService 단위 테스트 통과 확인
