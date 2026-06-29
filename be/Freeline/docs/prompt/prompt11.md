

# Role
당신은 프로젝트의 빌드 환경과 인프라 설정을 책임지는 리드 엔지니어입니다.

# Context
현재까지 작성한 코드를 Git에 커밋하기 전 마지막 점검을 하고 있습니다. 그런데 이전 작업 과정에서 시스템 인코딩 충돌(Windows 기본 인코딩 vs UTF-8)로 인해 일부 자바 파일의 한글(주석, Swagger 설명, Exception 메시지, Test 데이터 등)이 깨져서 저장된 것을 발견했습니다.

# Task
프로젝트 전체에 완벽하게 `UTF-8` 인코딩을 강제 적용하고, 이미 깨져버린 한글 문자열들을 정상적으로 복구해 주십시오.

예시로 현재 다음 파일들이 있습니다
C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\common\error\ErrorCode.java
C:\SSAFY\Project\semester2_01\be\Freeline\src\main\java\com\freeline\common\util\LoggingUtils.java

# Action Items

**1. Gradle 빌드 인코딩 설정 (UTF-8 강제)**
`build.gradle` 파일의 맨 아래에 다음 설정을 추가하여, 자바 컴파일 및 테스트 시 무조건 UTF-8을 사용하도록 보장하십시오.

```groovy
tasks.withType(JavaCompile) {
    options.encoding = 'UTF-8'
}
tasks.withType(Test) {
    systemProperty 'file.encoding', 'UTF-8'
}
```

2. IntelliJ 프로젝트 인코딩 설정
프로젝트와 프로퍼티 파일의 기본 인코딩이 UTF-8이 되도록 설정하십시오.

3. 깨진 한글 문자열 복구 (가장 중요)
src/main/java 및 src/test/java 하위의 파일들을 스캔하여, '', '占', '???', 외계어 등으로 깨져있는 한글 리터럴 및 주석을 찾아 문맥에 맞게 정상적인 한글로 복구하십시오.

주요 점검 대상: EventCreateReqDto, EventController, ErrorCode (예: 행사 종료일 관련 메시지), EventServiceTest (한글 테스트 명 및 검증 데이터)

4. 검증
수정을 마친 후 ./gradlew clean build -x test를 실행하여 인코딩 관련 컴파일 에러 없이 빌드가 성공하는지 확인하고 보고해 주십시오.
