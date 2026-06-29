# answer75

## 1. 작업 개요

`docs/prompt/prompt75.md`의 요구에 따라 `boothmap` 도메인 관련 Controller, Service, Repository, Entity, DTO, 테스트 코드를 전수 조사해 현재 백엔드 구현 상태를 진단했다.

조사 대상 API는 아래 4개다.

1. `GET /api/v1/boothmaps/events/{eventId}`
2. `PUT /api/v1/boothmaps/events/{eventId}/areas/bulk`
3. `POST /api/v1/boothmaps/events/{eventId}/image`
4. `PUT /api/v1/boothmaps/events/{eventId}/snapshot`

이번 작업은 **코드 수정이 아니라 현재 상태 분석**만 수행했다.

---

## 2. 한 줄 결론

백엔드 기준으로 보면 **부스 지도 기능의 뼈대와 핵심 Happy Path는 이미 구현되어 있으며, 전체 진행률은 약 75% 수준**으로 판단된다.

다만 아래 항목들이 빠져 있어 “완성” 상태로 보기는 어렵다.

- 행사 주최자 권한 및 소유권 검증 부재
- AI 분석 결과를 `booth_map_areas`에 즉시 반영하지 않고 `mapping_snapshot`에만 임시 저장
- 스냅샷 저장은 있지만 조회/복원 흐름은 약함
- 벌크 저장 시 부스 소속 검증, 좌표값 범위 검증, 중복 검증 부족
- 테스트가 업로드/AI/스냅샷 저장 경로를 거의 커버하지 않음

즉, **기능이 “없는” 상태는 아니고, 핵심 API는 모두 존재한다.** 하지만 **보안, 정합성, 운영 완성도**가 아직 부족하다.

---

## 3. 조사한 실제 코드 구조

확인한 주요 파일은 아래와 같다.

- `src/main/java/com/freeline/domain/boothmap/controller/BoothMapController.java`
- `src/main/java/com/freeline/domain/boothmap/service/BoothMapService.java`
- `src/main/java/com/freeline/domain/boothmap/client/AiVisionClient.java`
- `src/main/java/com/freeline/domain/boothmap/entity/EventMap.java`
- `src/main/java/com/freeline/domain/boothmap/entity/BoothMapArea.java`
- `src/main/java/com/freeline/domain/boothmap/repository/EventMapRepository.java`
- `src/main/java/com/freeline/domain/boothmap/repository/BoothMapAreaRepository.java`
- `src/main/java/com/freeline/domain/boothmap/dto/request/BoothMapAreaBulkUpsertReqDto.java`
- `src/main/java/com/freeline/domain/boothmap/dto/request/MappingSnapshotUpdateReqDto.java`
- `src/main/java/com/freeline/domain/boothmap/dto/response/BoothMapResDto.java`
- `src/main/java/com/freeline/domain/boothmap/dto/response/BoothMapAreaResDto.java`
- `src/main/java/com/freeline/domain/boothmap/dto/response/BoothAreaDraftDto.java`
- `src/main/java/com/freeline/domain/boothmap/dto/response/EventMapUploadResDto.java`
- `src/test/java/com/freeline/domain/boothmap/service/BoothMapServiceTest.java`

DB 스키마도 함께 확인했다.

- `src/main/resources/ddl.sql`
  - `event_maps`
  - `booth_map_areas`

---

## 4. API별 구현 상태 분석

### 4-1. `POST /api/v1/boothmaps/events/{eventId}/image`

## 현재 구현 여부

구현되어 있다.

Controller에는 아래 엔드포인트가 존재한다.

```java
@PostMapping(value = "/events/{eventId}/image", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
public ResponseEntity<BaseResponse<EventMapUploadResDto>> upsertEventMap(
        @PathVariable final Long eventId,
        @RequestPart("file") final MultipartFile file,
        @RequestParam(defaultValue = "true") final Boolean isVisible
) {
    final EventMapUploadResDto response = boothMapService.upsertEventMap(eventId, file, Boolean.TRUE.equals(isVisible));
    return ResponseUtils.ok(response);
}
```

### 실제 동작 흐름

`BoothMapService.upsertEventMap(...)`에서 아래 순서로 처리한다.

1. `eventRepository.existsById(eventId)`로 행사 존재 여부 확인
2. `fileService.uploadFile(file, "map")` 호출
3. 내부적으로 `CloudflareStorageUtil.uploadFile(...)`를 통해 S3 호환 스토리지(Cloudflare R2)에 업로드
4. `event_maps` 테이블에 이미지 URL과 `visible` 상태 저장
5. 저장된 공개 이미지 URL을 기준으로 `AiVisionClient.analyzeMapImage(...)` 호출
6. AI 응답의 `x, y, width, height` 픽셀 좌표를 비율값(`xRatio`, `yRatio`, `widthRatio`, `heightRatio`)으로 변환
7. 변환 결과를 `drafts`로 응답에 포함
8. 동시에 `mapping_snapshot` 컬럼에 JSON 문자열로 저장

### 확인된 구현 근거

- 파일 업로드: `BoothMapService.upsertEventMap(...)`
- 스토리지 업로드: `FileServiceImpl.uploadFile(...)` -> `CloudflareStorageUtil.uploadFile(...)`
- AI 호출: `AiVisionClient.analyzeMapImage(...)`
- `/api/analyze` 호출: `AiVisionClient` 내부 `restClient.post().uri("/api/analyze")`
- AI 결과 파싱: `AiAnalysisResult`, `AiBoothRect` record
- 비율 변환: `convertToRatioDrafts(...)`
- 스냅샷 저장: `saved.updateMappingSnapshot(snapshotJson)`

### 중요한 판단

이 API는 **“업로드 + AI 분석 + 임시 draft 반환”까지는 구현 완료**다.

하지만 **AI 분석 결과를 `booth_map_areas` 테이블에 자동 저장하는 로직은 없다.**

즉, 현재 구조는 아래와 같다.

- AI 결과 -> `drafts` 응답으로 반환
- AI 결과 -> `event_maps.mapping_snapshot`에 임시 저장
- AI 결과 -> `booth_map_areas`에는 저장하지 않음

따라서 프롬프트의 “분석된 좌표 데이터를 DB에 초기 저장하는가?”라는 질문에 대한 답은 아래와 같다.

- `event_maps.mapping_snapshot`에는 저장한다.
- `booth_map_areas`에는 초기 저장하지 않는다.

즉, **임시 저장은 구현됨 / 최종 확정 저장은 미구현**이다.

### 구현률 판단

약 70%

구현된 부분:

- 이미지 업로드
- 이벤트 맵 저장
- AI 서버 연동
- AI 응답 파싱
- draft 응답 반환
- snapshot 저장

부족한 부분:

- AI 결과의 최종 DB 반영 자동화 부재
- 업로드 API 권한/소유권 검증 부재
- 업로드 및 AI 경로 테스트 부재

---

### 4-2. `PUT /api/v1/boothmaps/events/{eventId}/areas/bulk`

## 현재 구현 여부

구현되어 있다.

Controller와 Service가 모두 존재한다.

### 실제 동작 흐름

`BoothMapService.bulkUpsertBoothMapAreas(...)`의 실제 동작은 “행 단위 upsert”라기보다 **전체 교체(sync)** 방식이다.

처리 순서는 아래와 같다.

1. 행사 존재 여부 확인
2. 요청의 `eventMapId`로 `EventMap` 조회
3. `eventMap.eventId`와 path `eventId`가 일치하는지 확인
4. 기존 `booth_map_areas` 전체 삭제
5. 요청으로 들어온 `areas`를 새 `BoothMapArea` 엔티티 목록으로 변환
6. `saveAll(...)`로 일괄 저장
7. 현재 지도가 대표 visible 지도가 아니면 대표 지도로 승격

### 중요한 판단

프롬프트의 질문 “실제로 DB Update 또는 Insert 하는 비즈니스 로직이 존재하는가?”에 대한 답은 **예, 존재한다**이다.

다만 방식은 아래와 같다.

- 부분 수정형 upsert: 아님
- 전체 동기화형 replace: 맞음

즉, 기존 영역을 삭제한 뒤 새 목록을 다시 넣는 구조다.

### 현재 로직의 한계

핵심 저장은 동작하지만 정합성 검증이 약하다.

빠진 점은 아래와 같다.

1. `boothId`가 실제 존재하는지 저장 전에 검증하지 않음
2. 해당 `boothId`가 같은 `eventId` 소속인지 저장 전에 검증하지 않음
3. `xRatio`, `yRatio`, `widthRatio`, `heightRatio` 범위가 0~1인지 검증하지 않음
4. 영역 겹침, 중복 부스, 음수 좌표 같은 비즈니스 룰 검증이 없음
5. 행사 주최자 권한과 소유권 검증이 없음

DTO에는 `@NotNull`만 있고 좌표 범위 검증은 없다.

### 구현률 판단

약 80%

구현된 부분:

- 엔드포인트 존재
- DB 전체 교체 저장
- eventMap와 eventId 정합성 체크
- 대표 지도 전환

부족한 부분:

- boothId/eventId 관계 검증
- 좌표 유효성 검증
- 권한/소유권 검증
- 부분 수정형 upsert가 아닌 전체 replace 방식

---

### 4-3. `GET /api/v1/boothmaps/events/{eventId}`

## 현재 구현 여부

구현되어 있다.

### 실제 동작 흐름

`BoothMapService.getBoothMap(...)`는 아래 순서로 동작한다.

1. 행사 존재 여부 확인
2. `visible = true`인 가장 최신 `EventMap` 조회
3. 없으면 가장 최신 `EventMap` 조회
4. 해당 행사에 속한 모든 `Booth` 조회
5. 선택된 `eventMapId`에 연결된 `BoothMapArea` 목록 조회
6. 각 영역을 부스 정보와 조합해 `BoothMapAreaResDto`로 변환
7. 부스별 active waiting 수까지 조회해 응답에 포함
8. `BoothMapResDto(eventId, eventMapId, mapImageUrl, booths)`로 반환

### 응답 데이터 수준

프롬프트의 요구인 아래 항목은 이미 구현되어 있다.

- 저장된 지도 이미지 URL
- 해당 지도에 속한 모든 부스 영역 좌표
- 영역별 boothId
- 부스 이름
- 위치 코드
- 대기 수
- 긴급 마감 여부

즉, **DB에서 지도와 영역 데이터를 꺼내 DTO로 조립하는 조회 흐름은 구현 완료** 상태다.

### 중요한 한계

다만 조회 API는 **`mapping_snapshot`을 반환하지 않는다.**

현재 GET 응답은 오직 `booth_map_areas`에 확정 저장된 영역만 돌려준다.

이 말은 곧 아래를 의미한다.

- 업로드 직후 AI가 잡은 draft 박스는 `drafts` 응답으로만 받음
- draft는 `mapping_snapshot`에 저장될 수 있음
- 하지만 GET API는 `mapping_snapshot`을 읽어 복원하지 않음

따라서 프론트가 “임시 draft 복구”를 기대하고 있다면, 현재 백엔드는 그 경로를 제공하지 않는다.

이 부분은 사용자가 설명한 “새로고침/다시 진입 시 박스 상태가 이상해진다”는 현상과 연결될 가능성이 높다.

### 구현률 판단

약 85%

구현된 부분:

- 지도 조회
- 최신 visible 지도 fallback
- 영역 + 부스 정보 조합
- waitingCount까지 포함한 응답 조립

부족한 부분:

- `mapping_snapshot` 조회/복원 경로 없음
- 권한/소유권 검증 없음
- area에 대응하는 booth가 없으면 전체 조회가 `BOOTH_NOT_FOUND`로 실패할 수 있음

---

### 4-4. `PUT /api/v1/boothmaps/events/{eventId}/snapshot`

## 현재 구현 여부

구현되어 있다.

### 실제 동작 흐름

`BoothMapService.updateMappingSnapshot(...)`는 아래만 수행한다.

1. 행사 존재 여부 확인
2. `eventMapId` 조회
3. path `eventId`와 `eventMap.eventId` 일치 여부 확인
4. `mappingSnapshot` 문자열을 그대로 `event_maps.mapping_snapshot` 컬럼에 저장

### 중요한 판단

이 API는 **“임시 저장(write)” 전용으로 구현**되어 있다.

즉, 저장 자체는 된다. 하지만 아래가 없다.

- snapshot 내용 구조 검증
- snapshot 조회 API
- snapshot과 확정 영역 간 동기화 로직
- snapshot JSON 스키마 검증
- 권한/소유권 검증

### 구현률 판단

약 80%

구현된 부분:

- write API 존재
- DB 반영 존재

부족한 부분:

- read/restore 흐름 없음
- payload 구조 검증 없음
- 권한/소유권 검증 없음

---

## 5. 보안 및 소유권 검증 상태

이번 조사에서 가장 크게 드러난 미완성 요소는 **보안**이다.

`BoothMapController`에는 아래가 없다.

- `@PreAuthorize("hasRole('EVENT_ADMIN')")`
- `Authentication` 기반 사용자 식별
- `eventAdminId` 추출
- 행사 소유권 검증

즉, 현재 `boothmap` 관련 4개 API는 **행사 ID만 알면 접근 가능한 구조**에 가깝다.

서비스에서도 `validateEventExists(eventId)`만 수행하고, “이 행사를 요청자가 소유했는가”는 전혀 확인하지 않는다.

이 부분은 다른 도메인에서 이미 쓰고 있는 `getAuthorizedEvent(...)`, `validateEventOwnership(...)` 패턴과 비교하면 확실한 미구현 영역이다.

따라서 보안 완성도는 낮다.

---

## 6. 데이터 저장 구조 분석

### 6-1. `event_maps`

`event_maps` 테이블에는 아래 정보가 저장된다.

- `event_id`
- `image_path`
- `is_visible`
- `mapping_snapshot`

즉, 지도 원본 이미지와 임시 스냅샷은 여기 들어간다.

### 6-2. `booth_map_areas`

`booth_map_areas` 테이블에는 아래 정보가 저장된다.

- `event_map_id`
- `booth_id`
- `x_ratio`
- `y_ratio`
- `width_ratio`
- `height_ratio`

또한 `(event_map_id, booth_id)` 유니크 제약이 있다.

즉, **최종 확정 매핑**은 여기 저장되도록 설계되어 있다.

### 6-3. 현재 저장 전략의 의미

현재 저장 전략은 아래 2단계로 분리되어 있다.

1. AI 분석/사용자 편집 중 상태
   - `event_maps.mapping_snapshot`
2. 최종 확정 상태
   - `booth_map_areas`

설계 자체는 나쁘지 않다.

하지만 현재 구현에서는 아래가 비어 있다.

- snapshot을 다시 읽어오는 경로
- snapshot과 area를 정리해서 병합하는 경로
- 업로드 이후 draft를 자동으로 area로 승격하는 경로

즉, **쓰기 경로는 일부 있고 읽기/복원 경로는 약하다.**

---

## 7. 테스트 커버리지 분석

실제 테스트 파일 `BoothMapServiceTest`를 확인한 결과, 현재 검증 범위는 매우 제한적이다.

현재 존재하는 테스트:

1. 벌크 영역 저장 성공
2. 지도 조회 성공
3. 행사 없음 실패

없는 테스트:

- 지도 업로드 성공
- 지도 업로드 시 파일 업로드 연동
- AI 분석 성공/실패
- AI draft ratio 변환
- snapshot 저장
- 권한/소유권 검증
- 부스 불일치/좌표값 이상 케이스

즉, **코드는 존재하지만 가장 복잡한 경로인 업로드 + AI + snapshot 부분은 테스트로 거의 보호받지 못하고 있다.**

---

## 8. 현재 구현 완료/미완료 구분

## [완료된 부분]

1. `BoothMapController`에 4개 API 엔드포인트가 모두 존재한다.
2. 지도 이미지 업로드 후 외부 스토리지 URL 저장이 구현되어 있다.
3. 업로드한 이미지 URL을 기반으로 FastAPI AI 서버 `/api/analyze`를 호출하는 클라이언트가 구현되어 있다.
4. AI 응답 `x, y, width, height`를 비율 좌표로 변환하는 로직이 구현되어 있다.
5. AI 결과를 `drafts`로 응답하고, `mapping_snapshot` JSON으로 저장하는 로직이 구현되어 있다.
6. 벌크 저장 API는 실제로 `booth_map_areas`를 삭제 후 재삽입하는 DB 저장 로직을 수행한다.
7. 지도 조회 API는 지도 URL과 확정 영역 목록을 DTO로 조립해 반환한다.
8. 조회 시 부스 이름, 위치 코드, 대기 수, 긴급 마감 여부까지 포함한다.

## [작업이 필요한 부분 / 누락된 부분]

1. `EVENT_ADMIN` 권한 체크가 없다.
2. 요청 사용자가 해당 행사 소유자인지 검증하지 않는다.
3. AI 분석 결과를 `booth_map_areas`에 자동 초기 저장하지 않는다.
4. `mapping_snapshot`을 읽어오는 조회/복원 흐름이 없다.
5. bulk 저장 시 boothId가 실제 그 행사 소속인지 검증하지 않는다.
6. 좌표 비율 범위 검증이 없다.
7. snapshot JSON 구조 검증이 없다.
8. 업로드/AI/snapshot 경로 테스트가 부족하다.

---

## 9. 진행률 산정

전체 구현률은 **약 75%**로 판단한다.

산정 기준은 아래와 같다.

- API 엔드포인트 존재: 완료
- 저장소/엔티티/DTO 구조 존재: 완료
- 지도 업로드 및 저장: 완료
- AI 호출 및 응답 파싱: 완료
- 벌크 저장: 완료
- 지도 조회 응답: 완료
- snapshot 저장: 완료
- 권한/소유권: 미완료
- AI 결과의 최종 DB 반영 자동화: 미완료
- snapshot 복원 흐름: 미완료
- 정합성 검증 및 테스트 보강: 미완료

즉, “기능 골격이 없다”가 아니라 **“핵심 플로우는 있으나 마감이 덜 된 상태”**로 보는 것이 맞다.

---

## 10. 프론트 현상과 연결해서 해석한 백엔드 리스크

사용자가 설명한 “저장하거나 다시 들어오면 박스가 모두 증가한다”는 현상은 백엔드 관점에서 아래 불일치 구조와 관련 있을 가능성이 있다.

1. 업로드 API는 AI draft를 반환한다.
2. 그 draft는 `mapping_snapshot`에도 저장된다.
3. 하지만 GET API는 `mapping_snapshot`을 반환하지 않고 `booth_map_areas`만 반환한다.
4. bulk 저장은 전체 replace 방식이다.

즉, 프론트가 아래 둘 중 하나를 잘못 처리하면 중복 렌더링이 쉽게 발생할 수 있다.

- 로컬 draft 상태 + GET으로 받은 확정 영역 상태를 동시에 합치는 경우
- snapshot 상태와 area 상태를 분리하지 못하고 누적하는 경우

백엔드만 놓고 보면, 현재 API 계약은 “draft 상태”와 “확정 상태”를 명확히 나눠 저장하지만, 이를 복원/조회하는 일관된 읽기 API가 부족하다.

따라서 이 이슈는 프론트 단독 문제라기보다 **백엔드 계약 미완성 + 프론트 상태관리 결합 문제**일 가능성이 높다.

---

## 11. 실행 검증 결과

현재 분석 신뢰도를 높이기 위해 아래 테스트를 실제 실행했다.

```bash
.\gradlew.bat test --tests "com.freeline.domain.boothmap.service.BoothMapServiceTest" --console=plain
```

결과:

- `BUILD SUCCESSFUL`

즉, 현재 존재하는 `BoothMapServiceTest` 기준에서는 bulk 저장/조회 관련 기본 경로는 통과한다.

다만 앞서 정리한 것처럼 이 테스트는 업로드/AI/snapshot 경로를 충분히 검증하지 않는다.

---

## 12. 다음 작업 방향

다음 단계는 아래 순서가 가장 적절하다.

1. `BoothMapController` 전 API에 `EVENT_ADMIN` 권한과 행사 소유권 검증을 추가한다.
2. `POST /image` 이후 AI draft를 어떻게 취급할지 계약을 확정한다.
   - `mapping_snapshot`만 사용할지
   - `booth_map_areas`에 초기 저장까지 할지
3. `GET /events/{eventId}`가 확정 영역만 반환할지, snapshot도 함께 반환할지 API 계약을 명확히 정한다.
4. `PUT /areas/bulk`에 booth 소속 검증, 좌표 범위 검증, 중복 검증을 추가한다.
5. `BoothMapServiceTest`에 업로드/AI/snapshot 관련 테스트를 보강한다.

---

## 13. 최종 정리

현재 Spring Boot 백엔드의 부스 지도 기능은 **기능 자체가 없는 상태가 아니라, 이미 상당 부분 구현된 상태**다.

특히 아래는 이미 가능하다.

- 지도 업로드
- 외부 스토리지 저장
- AI 서버 호출
- AI 바운딩 박스 draft 반환
- snapshot 저장
- 확정 영역 bulk 저장
- 지도 + 부스 영역 조회

반면 아래는 아직 미완성이다.

- 권한/소유권 보안
- draft와 확정 영역 간 읽기 계약 정리
- AI 결과 자동 확정 저장 여부
- 정합성 검증
- 업로드/AI/snapshot 테스트 보강

따라서 현재 상태를 가장 정확하게 표현하면 아래와 같다.

**“부스 지도 백엔드는 75% 정도 구현되어 있으며, 핵심 기능은 살아 있지만 운영 가능한 완성본으로 보기엔 보안과 상태 일관성 마감이 부족하다.”**
