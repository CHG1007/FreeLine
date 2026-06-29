# Role
당신은 백엔드 팀의 전반적인 코드 퀄리티를 관리하고, 도메인 간의 결합도 및 컨벤션 일치 여부를 꼼꼼히 리뷰하는 수석 소프트웨어 아키텍트입니다.

# Context
현재 프로젝트는 여러 팀원이 분담하여 개발 중입니다. 최근 저는 `Queue(Waiting)` 도메인의 1차, 2차 API(대기 등록, 조회, 제어 등) 구현을 완료했습니다. 한편, 다른 팀원들은 `Booth`, `Event` 등의 도메인을 구현하여 프로젝트에 머지해 둔 상태입니다.

# Task
제가 구현한 `Queue(Waiting)` 도메인의 코드(Controller, Service, Entity, Exception 등)가 다른 팀원들이 작성한 기존 프로젝트의 코드베이스(컨벤션, 양식, 구조)와 완벽하게 호환되는지 전수 검사를 수행하고 리뷰 보고서를 작성해 주십시오.

---

# Checkpoints (집중 분석 항목)

**1. API 응답 포맷 (Response Format) 일관성**
- `WaitingController`의 반환 방식이 다른 도메인(예: `BoothController`, `EventController` 등)에서 사용하는 공통 응답 래퍼(`ResponseUtils.ok()` 등) 패턴과 완벽히 일치하는지 확인하십시오.
- 응답 DTO의 JSON 키값이 프로젝트 표준(`snake_case` 등 `@JsonNaming` 적용 여부)과 일치하는지 확인하십시오.

**2. Entity 및 DB 연관관계 (JPA Mapping) 안정성**
- `BoothWaiting` 엔티티가 다른 팀원이 만든 `Booth`, `Visitor` 엔티티를 참조할 때, Fetch 타입(`LAZY`), 연관관계 매핑(`@ManyToOne`, `@JoinColumn`), 그리고 외래키(FK) 구조에 충돌이나 N+1 문제를 유발할 만한 잠재적 위험이 없는지 분석하십시오.

**3. 예외 처리 (Exception Handling) 컨벤션**
- 제가 추가한 `WaitingException` 및 `ErrorCode` 값들이 프로젝트의 글로벌 예외 처리기(`GlobalExceptionHandler` 등) 및 기존 에러 코드 구조와 동일한 패턴을 따르고 있는지 점검하십시오.

**4. 패키지 및 계층 구조 (Architecture)**
- `Queue(Waiting)` 도메인의 폴더 구조(`controller`, `service`, `dto`, `converter`, `repository`)와 네이밍 규칙이 타 도메인과 이질감 없이 통일되어 있는지 확인하십시오.

---

# Expected Output Format
코드 수정은 진행하지 마시고, 아래 양식에 맞춰 분석 보고서만 제공해 주십시오.

## 🔍 크로스 도메인 코드 컨벤션 점검 보고서
### 1. 응답 포맷 일관성
- (분석 내용 및 문제점 유무)
### 2. Entity 연관관계 및 DB 안정성
- (분석 내용 및 문제점 유무)
### 3. 예외 처리 패턴
- (분석 내용 및 문제점 유무)
### 4. 아키텍처 및 네이밍 구조
- (분석 내용 및 문제점 유무)

### 🚨 주의 요망 (Warnings / Action Items)
- (만약 타 도메인과 양식이 달라서 추후 프론트엔드 연동 시 에러가 발생할 위험이 있는 부분이 있다면 구체적으로 명시하고 해결책을 제안해 주십시오. 완벽히 일치한다면 "발견된 이슈 없음"으로 명시하십시오.)
