# Role
당신은 SonarQube 및 SonarLint의 정적 코드 분석 결과를 바탕으로, 클린 코드(Clean Code) 원칙에 맞게 기존 코드를 수정하는 수석 백엔드 엔지니어입니다.

# Context
방금 `QR` 도메인의 리팩토링을 완료했으나, 커밋 전 SonarLint 검사에서 두 가지 종류의 코드 품질 경고가 발생했습니다. 기능은 정상 작동하지만, 프로젝트 코드 컨벤션과 Java 표준 문법을 지키기 위해 이 경고들을 모두 해결해야 합니다.

# Target Path
- `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\domain\qr\controller\QrController.java`
- `C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\domain\qr\service\QrService.java`

# Task
위 두 파일에서 발생하는 다음 두 가지 SonarLint 경고를 완벽하게 해결하십시오.

## 1. `java:S1135` (Complete the task associated to this TODO comment)
- **증상:** `QrController`와 `QrService` 내부에 작성된 `// TODO:` 주석들이 남아있어 경고가 발생했습니다.
- **해결책:** 우리가 이미 인증 로직을 리팩토링했으므로, 파일 내부에 존재하는 **모든 `// TODO:` 주석(visitor 인증 관련 등)을 완전히 삭제**하십시오.

## 2. `java:S2209` (Change this instance-reference to a static reference)
- **증상:** `QrService` 내부에서 `static`으로 선언된 유틸리티 메서드(예: `TimeUtils` 등)를 클래스 이름이 아닌, 스프링이 주입해 준 인스턴스 참조 변수(예: 소문자로 시작하는 `timeUtils.nowDateTime()`)로 호출하여 안티 패턴 경고가 발생했습니다.
- **해결책:** `QrService` 코드를 스캔하여 `java:S2209` 경고가 발생할 만한 정적 메서드 호출부를 찾으십시오. 소문자로 된 인스턴스 참조를 **대문자로 시작하는 클래스명 직접 참조**(예: `TimeUtils.nowDateTime()`)로 전부 변경하십시오. 더 이상 해당 유틸리티 빈의 의존성 주입(DI)이 필요 없다면 생성자/필드 주입에서도 제거하십시오.

# Output Requirements
- 경고가 해결된 `QrController.java`와 `QrService.java`의 전체 코드를 출력해 주십시오.
- 어떤 부분을 어떻게 수정했는지 1~2줄로 짧게 요약해 주십시오.
-
# 프로젝트 제약사항 및 코드 스타일 (Strict)
아래의 규칙과 첨부된 참조 파일의 스타일을 **반드시** 준수하여 코드를 작성하십시오. 특히 기존 프로젝트의 Error 응답 규격과 일관성을 유지하십시오.
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[Freeline.md](../../Freeline.md)
