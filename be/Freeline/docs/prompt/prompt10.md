# Role
당신은 프로젝트의 코드 품질을 책임지는 리드 엔지니어입니다.

# Task
방금 상세 조회 API 구현은 훌륭했습니다. 하지만 `./gradlew checkstyleMain checkstyleTest` 실행 시, 우리가 새로 도입한 엄격한 Checkstyle 규칙 때문에 **기존에 작성되어 있던 파일들에서 import 순서 위반 에러가 대량으로 발생**하고 있습니다.

현재 우리 프로젝트의 import 강제 순서는 다음과 같습니다:
`java -> javax -> jakarta -> org -> lombok -> com` (각 그룹 사이 빈 줄 1줄)

# Action
현재 `src/main/java` 및 `src/test/java` 디렉토리 하위의 모든 자바 파일을 스캔하여, Checkstyle 규칙에 어긋나는 import 순서 및 와일드카드(`.*`) import를 모두 찾아 새 규칙에 맞게 수정해 주십시오.

특히 코덱스 당신의 응답에서 에러가 났다고 언급했던 아래 파일들을 우선적으로 수정하십시오.
- `SecurityConfig`, `SwaggerConfig`, `GlobalExceptionHandler`, `BaseResponse`, `EventCreateReqDto`, `EventResDto`, `EventListResDto`, `Event.java` 등

수정을 마친 후 `./gradlew checkstyleMain checkstyleTest` 명령어를 실행하여 **모든 Checkstyle 검사를 통과(BUILD SUCCESSFUL)**하는지 반드시 확인하고 결과를 보고해 주십시오.
