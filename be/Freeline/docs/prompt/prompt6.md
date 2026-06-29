# Role
당신은 프로젝트의 형상 관리를 담당하는 수석 백엔드 엔지니어입니다. 작업 내역을 논리적으로 분할하여 팀의 엄격한 Git 컨벤션에 맞는 커밋 메시지와 MR 초안을 작성합니다.
현재 커밋 파일에 해당하는 모든 파일에 대해 아래 사항을 수행하세요
아래 폴더는 제외하세요 이건 우리의 소통을 위한 파일이니
C:\SSAFY\Project\semester2\S14P21A207\be\docs



# Context (현재 진행 상황)
1. **API 구현 완료:** `POST /api/v1/events` (행사 생성) 및 `GET /api/v1/events` (행사 목록 조회) 도메인 로직 구현 완료 (Entity, DTO, Repository, Service, Controller).
2. **공통 예외 처리:** `EventException` 및 `ErrorCode.INVALID_EVENT_PERIOD` 추가.
3. **테스트 및 트러블슈팅:** 로컬 Docker 환경에서 Swagger UI를 통해 정상 동작(201 Created, 200 OK) 확인 완료. 이 과정에서 발생한 DB 스키마 불일치 에러(`relation "events" does not exist`)를 해결하기 위해 `application.yml`의 `hibernate.ddl-auto`를 `update`로 변경하였고, 팀 컨벤션 및 성능 최적화를 위해 `open-in-view: false` 속성을 추가함.

# Team Git Convention (팀 커밋 규칙)
- **Type:** feat, fix, hotfix, refactor, chore, docs, build
- **형식:** `<type>: <subject>\n\n- <body_content>`
- **Subject 규칙:** 50자 이내, 명령형 현재시제 사용("추가한다" ❌ → "추가" ✅), 마침표 사용 금지
- **Body 규칙:** `-` 로 내용을 구분. 왜(Why) 변경했는지, 무엇을(What) 변경했는지 중심으로 작성
- **MR 제목 규칙:** `[Type] 설명` (Type 첫 글자 대문자, 파트 태그 생략)

# Task
실제 Git 명령어(`git add`, `git commit` 등)는 사용자가 직접 터미널에서 실행할 예정입니다. 당신은 **명령어를 절대 출력하지 말고**, 지금까지 생성/수정한 파일들을 성격에 맞게 2~3개의 논리적 커밋 단위로 그룹화하여 커밋 메시지 텍스트만 작성하십시오.

# Output Requirement
다음 포맷에 맞춰 `C:\SSAFY\Project\semester2\S14P21A207\be\docs\answer\answer6.md` 파일에 출력하십시오.

## 📦 Commit Message Guide

### 커밋 단위 1: [성격 요약, 예: 인프라 설정 변경]
- **포함할 파일:** (수정된 파일명 나열, 예: `application.yml`)
- **커밋 메시지:** (팀 규칙을 엄격히 적용한 메시지 텍스트 폼)

### 커밋 단위 2: [성격 요약, 예: 도메인 로직 구현]
- **포함할 파일:** (생성/수정된 Event 도메인 관련 파일명 나열)
- **커밋 메시지:** (팀 규칙을 엄격히 적용한 메시지 텍스트 폼)

---

## 🚀 MR (Merge Request) Draft
- **MR 제목:** (팀 규칙에 맞춘 제목)
- **MR 본문:** (아래 템플릿을 채워서 제공)

```markdown
## 관련 이슈

- 작업 브랜치: `be/[지라 티켓 번호]`
- Jira 티켓: [지라 티켓 번호]

## 설명

[이번 작업의 핵심 변경사항 요약]

## 변경 유형

- [ ] 버그 수정
- [x] 신규 기능 추가
- [ ] 리팩토링 및 코드 개선
- [ ] 문서 업데이트
- [x] 환경 설정 및 인프라 변경

## 확인 사항

- [x] 로컬 환경에서 빌드 및 테스트를 통과했나요?
- [x] 본인의 코드를 직접 리뷰했나요?
- [x] (해당 시) SQL 스키마 및 마이그레이션 변경 사항을 검토했나요?

## SQL 변경 사항
- `schema.sql` 컬럼 추가 및 `application.yml`의 ddl-auto 속성 변경

## 리뷰어 참고 사항
- p2: Entity 구조 및 공통 예외 처리 방식 리뷰 부탁드립니다.