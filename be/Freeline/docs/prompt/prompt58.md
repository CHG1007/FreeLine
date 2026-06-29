# Context
이미지 업로드 로직 반영 후 푸시를 진행했으나, 프로젝트의 Checkstyle 및 정적 분석 도구에서 다수의 오류와 경고가 발생했습니다. 코드 기능은 유지하되, 다음 스타일 규칙을 엄격히 준수하여 수정해 주십시오.

# Task: 코드 스타일 및 경고 해결
1. **Static Import 제거 (AvoidStaticImport):**
    - `EventService.java` 상단에 있는 `EventConverter` 관련 모든 static import를 제거하십시오.
    - 코드 본문에서 `toEntity()`, `toEventResDto()` 등을 직접 호출하던 부분을 `EventConverter.toEntity()`, `EventConverter.toEventResDto()`와 같이 클래스명을 포함한 정적 참조 방식으로 모두 교체하십시오.

2. **Import 순서 정렬 (ImportOrder):**
    - `EventService.java`와 `EventController.java`에서 `Checkstyle`이 지적한 import 순서를 수정하십시오. (보통 java -> javax/jakarta -> org -> com 순서로 그룹화하여 정렬)

3. **불필요한 매개변수 및 경고 제거:**
    - `EventService.java`에서 사용되지 않는 매개변수 `eventAdminId`를 제거하거나 로직에 맞게 처리하십시오.
    - `com.freeline.common.util.TimeUtils.nowDateTime()` 호출 시 인스턴스가 아닌 클래스명(`TimeUtils`)을 통한 정적 호출로 변경하십시오.
    - 람다식을 메서드 참조(Method Reference)로 변경 가능한 부분은 모두 수정하십시오.

4. **설정 파일 경고 확인:**
    - `application.yml` 및 `application-live.yml`에서 발생한 '구성 프로퍼티 해결 불가' 경고는 해당 설정값이 프로젝트의 `@ConfigurationProperties`와 매핑되는지 점검하고, 오타가 있다면 수정하십시오.

# Output Requirements
- Checkstyle 규칙을 완벽히 통과하는 `EventService.java`, `EventController.java`의 전체 코드
- 수정된 `application.yml`, `application-live.yml` 설정 내용
- 더 이상 `static import`를 사용하지 않음을 확인하는 최종 보고

다음 팀 코드 규칙 지킬것
[intellij-java-codestyle.xml](../../config/codestyle/intellij-java-codestyle.xml)
[checkstyle.xml](../../config/checkstyle/checkstyle.xml)
[STYLE_SETUP.md](../../config/STYLE_SETUP.md)
[Freeline.md](../../Freeline.md)
