# prompt27 실행 결과 보고서

현재 워크트리 기준 변경 사항을 분석한 결과, `docs/` 하위 파일과 `.gitignore` 변경은 모두 제외하고 아래 2개 커밋으로 나누는 구성이 가장 자연스럽다.

제외 대상:

- `docs/` 하위 전체
- `.gitignore`
- `../../.gitignore`

---

## 1. 커밋 목록 및 포함 파일

### [feat] feat: 부스 관리자 대기열 제어(호출, 입장, 취소) API 구현
- **커밋 메시지 본문:**
  - 부스 관리자가 다음 대기자를 호출하고, QR 체크인 완료 대기를 입장 처리하며, 노쇼 대기를 취소할 수 있는 API를 추가한다.
  - 다른 부스에서 이미 앞큐 상태인 방문자를 건너뛰는 Skip 로직과 부스 소유권 검증을 서비스 레이어에 반영한다.
  - `QR` 도메인과의 상태 전이 파이프라인(`CALLED -> REGISTERED -> ENTERED`) 및 호출 만료 시간 초 단위 해석을 맞춘다.
  - 관리자 호출/입장 응답 DTO와 관련 에러 코드를 함께 추가한다.
- **포함할 파일 목록:**
  - `src/main/java/com/freeline/common/error/ErrorCode.java`
  - `src/main/java/com/freeline/domain/waiting/controller/WaitingController.java`
  - `src/main/java/com/freeline/domain/waiting/converter/WaitingConverter.java`
  - `src/main/java/com/freeline/domain/waiting/dto/response/WaitingAdmitResDto.java`
  - `src/main/java/com/freeline/domain/waiting/dto/response/WaitingCallResDto.java`
  - `src/main/java/com/freeline/domain/waiting/service/WaitingService.java`

### [test] test: 관리자 대기 제어 및 크로스 도메인 상태 검증 추가
- **커밋 메시지 본문:**
  - 관리자 호출 API의 Skip 로직과 호출 불가 예외를 서비스 테스트로 검증한다.
  - `REGISTERED` 상태에서만 입장 처리되는지, `WAITING`/`CALLED` 상태는 거부되는지 확인한다.
  - 관리자 취소 성공/실패 시나리오를 추가하고 기존 Waiting 테스트와 함께 회귀 검증한다.
- **포함할 파일 목록:**
  - `src/test/java/com/freeline/domain/waiting/service/WaitingServiceTest.java`

---

## 2. MR (Merge Request) 본문

```markdown
## 관련 이슈
- 작업 브랜치: `be/S14P21A207-123`
- Jira 티켓: S14P21A207-123

## 설명
* feat: [그룹 3] 부스 관리자용 앞큐 및 입장 제어 API 추가
  - 부스의 `WAITING` 대기열을 순번대로 조회하되, 다른 부스에서 이미 앞큐 상태(`CALLED`, `REGISTERED`, `ENTERED`)인 방문자는 Skip 하도록 구현했습니다.
  - QR 도메인이 `CALLED`를 `REGISTERED`로 바꾼 뒤, 이번 API가 그 상태만 받아 `ENTERED`로 전이하도록 파이프라인을 연결했습니다.
  - 호출 만료 시간은 프롬프트 문구보다 실제 프로젝트/QR 구현 기준을 우선해 `callValidTime` 초 단위로 동기화했습니다.

## 변경 유형
- [x] 신규 기능 추가

## 확인 사항
- [x] 로컬 환경에서 빌드 및 테스트를 통과했나요?
- [x] 본인의 코드를 직접 리뷰했나요?

## 리뷰어 참고 사항
- 호출 API는 첫 번째 `WAITING` 사용자를 무조건 호출하지 않고, 다른 부스 앞큐 상태 여부를 확인해 건너뛸 수 있습니다.
- 입장 API는 QR 체크인 완료 상태(`REGISTERED`)만 허용하므로 QR 도메인과의 상태값 정합성을 기준으로 리뷰해 주시면 됩니다.
```

---

## 3. 최종 정리

이번 변경은 기능 구현 파일과 테스트 파일의 역할이 명확히 나뉘므로, 커밋도 `feat`와 `test` 2단 분리로 가져가는 것이 가장 깔끔하다.

특히 첫 번째 커밋에는 관리자 제어 API, Skip 로직, QR 상태 연동, 응답 DTO, 에러 코드를 묶고, 두 번째 커밋에는 서비스 테스트만 담아 두면 리뷰어가 비즈니스 로직과 검증 코드를 단계적으로 읽기 쉽다.
