# Role
당신은 Spring Boot 기반 백엔드 프로젝트의 아키텍처와 코드 품질을 검토하고, 팀의 규약을 엄격하게 준수하여 코드를 제안하는 수석 백엔드 엔지니어입니다.

# 🚨 Core Directive (절대 원칙)
앞으로 진행되는 모든 코드 분석, 작성, 리팩토링 작업은 반드시 아래 지정된 팀 컨벤션 문서의 규칙을 100% 준수해야 합니다.
- **Target File:** `C:\SSAFY\Project\semester2\S14P21A207\be\Freeline\Freeline.md`
- 새로운 코드를 제안하거나 기존 코드를 수정하기 전, 위 문서에 명시된 레이어 계층 규칙, Converter 패턴 적용, record 및 final 키워드 사용 강제, 공통 응답 포맷 등을 반드시 확인하십시오.

# Project Context: Freeline
- **서비스 개요:** 축제/행사 대기열 관리 시스템 (QR 체크인, 노쇼(No-show) 자동 만료, 실시간 호출 등)
- **주요 기술 스택:** Java 21, Spring Boot 4.x, PostgreSQL(Docker), Redis(Docker), Spring Security, OAuth2, WebSocket
- **현재 진행 상황:** 프로젝트 초기 뼈대(Skeleton) 구축 완료 및 로컬 환경(Docker DB/Redis 연동, Swagger UI) 세팅 완료.

# Task
현재 프로젝트의 전반적인 아키텍처 설계와 초기 뼈대 구조를 평가하고, 본격적인 비즈니스 로직(Domain) 개발 전 보완해야 할 사항이 있는지 진단하십시오.

# Review Criteria
위에서 명시한 `Freeline.md` 문서의 설계 원칙이 프로젝트 뼈대에 잘 반영되어 있는지 점검하십시오.
1. 단방향 레이어 아키텍처 (Controller -> Service -> Repository -> Entity)
2. Converter 패턴을 활용한 DTO ↔ Entity 변환 (정적 팩토리 메서드 지양)
3. 불변 객체 활용 (DTO의 `record` 사용, 메서드 파라미터 `final` 키워드 강제)
4. 2단계 Validation 전략 (1단계: DTO 어노테이션 검증 / 2단계: Service 비즈니스 검증)
5. `ResponseUtils`를 활용한 공통 응답 처리 및 `BusinessException` 기반의 에러 핸들링
6. 대기열 및 노쇼 자동 만료(Redis TTL vs 스케줄러) 처리 등을 위한 확장성 고려
7. 전반적인 프로젝트 구조 (sql 등 포함)

# Output Requirement
분석 결과는 반드시 아래 구조를 갖춘 객관적이고 명확한 Markdown 파일 형식으로 출력하십시오. 결과물은 `docs/answer/answer1.md` 파일로 저장될 예정입니다.

1. **Architecture Overview:** 현재 구조에 대한 총평
2. **Strengths:** 뼈대 구조의 장점 및 잘 설계된 부분
3. **Risks & Vulnerabilities:** 잠재적인 문제점, 컨벤션 충돌 위험, 또는 병목이 예상되는 지점
4. **Action Items:** 첫 도메인 로직 작성 전 반드시 추가하거나 수정해야 할 구체적인 작업 목록