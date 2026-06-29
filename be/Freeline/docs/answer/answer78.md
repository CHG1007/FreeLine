# answer78

## 1. 작업 결론

`docs/prompt/prompt78.md` 기준으로 `BoothMapService.java`와 `BoothMapServiceTest.java`의 연동 지점을 다시 점검하고, 실제 테스트 코드를 보강한 뒤 Gradle 검증까지 수행했다.

이번 작업의 결론은 아래와 같다.

1. `BoothMapService.java`는 구조상 중괄호 꼬임이 없고, 문제로 지목된 스트림도 `.toList()`로 정상 종료된다.
2. `getAuthorizedEvent(eventAdminId, eventId)` 기반 권한 검증이 `get`, `bulk`, `upload`, `snapshot` 네 경로에 모두 적용되어 있다.
3. 구버전 `validateEventExists(...)` 또는 `validateEventOwnership(eventId)` 잔존 로직은 없다.
4. `BoothMapServiceTest.java`는 `tools.jackson.databind.ObjectMapper` 기준으로 정리했고, 최신 서비스 시그니처에 맞춘 테스트를 추가했다.
5. 특히 기존 테스트가 충분히 검증하지 않던 `updateMappingSnapshot(...)`, `upsertEventMap(...)` 연동 케이스를 새로 추가해 `bulk`, `get`, `upload`, `snapshot` 전 경로를 테스트에서 직접 따라가도록 보강했다.

즉, 이번 결과물은 "서비스 소스 구조 점검 + 테스트 연동 보강 + 대상 범위 Gradle 검증 완료" 상태다.

---

## 2. 실제 수정 사항

### 2-1. `BoothMapService.java`

서비스 로직 자체의 핵심 동작은 이미 올바른 상태였기 때문에, 동작 변경은 하지 않고 프롬프트가 요구한 연동 포인트를 명시적으로 표시하는 `// [LINKAGE_FIXED]` 주석만 최소 범위로 추가했다.

반영한 확인 포인트는 다음과 같다.

- `bulkUpsertBoothMapAreas(...)`에서 공통 권한 검증 사용
- `request.areas().stream()` 결과가 `.toList()`로 종료됨
- `updateMappingSnapshot(...)`도 동일한 권한 검증 사용
- `getBoothMap(...)`도 동일한 권한 검증 사용
- `upsertEventMap(...)`도 동일한 권한 검증 사용
- `getAuthorizedEvent(...)`가 구버전 검증 흐름을 대체한다는 점 명시

### 2-2. `BoothMapServiceTest.java`

테스트 파일은 실질적으로 보강했다.

수정/보강한 핵심은 다음과 같다.

1. `tools.jackson.databind.ObjectMapper` 유지
2. `MultipartFile`, `FileInfo`, `MappingSnapshotUpdateReqDto`, `EventMapUploadResDto`, `Map` 임포트 추가
3. `upsertEventMap(...)` 테스트를 위해 `@Mock MultipartFile multipartFile` 추가
4. 기존 `bulk`, `get` 테스트를 최신 시그니처 기준으로 정리
5. `updateMappingSnapshot_updatesSnapshotAfterAuthorization()` 추가
6. `upsertEventMap_usesToolsJacksonMockingAndStoresAiDrafts()` 추가
7. `objectMapper.writeValueAsString(...)` 스텁을 `tools.jackson` 기준으로 맞춤
8. 변경 연동 지점마다 `// [LINKAGE_FIXED]` 주석 추가

특히 `upsertEventMap(...)` 테스트에서는 아래를 함께 검증했다.

- `fileService.uploadFile(...)` 호출 연동
- `AiVisionClient.analyzeMapImage(...)` 호출 연동
- `objectMapper.writeValueAsString(...)` 호출 연동
- AI draft 비율 계산 결과
- `mappingSnapshot` 저장 결과
- `visible=true` 반영 결과

---

## 3. 실행 및 검증 결과

### 3-1. 대상 테스트 실행

실행 명령:

```bash
cd be/Freeline
.\gradlew.bat test --tests "com.freeline.domain.boothmap.service.BoothMapServiceTest" --console=plain --rerun-tasks
```

결과:

```text
> Task :compileJava
> Task :processResources
> Task :classes
> Task :compileTestJava
> Task :processTestResources
> Task :testClasses
> Task :test

BUILD SUCCESSFUL in 18s
```

### 3-2. 체크스타일 실행

실행 명령:

```bash
cd be/Freeline
.\gradlew.bat checkstyleMain checkstyleTest --console=plain
```

결과:

```text
> Task :compileJava UP-TO-DATE
> Task :processResources UP-TO-DATE
> Task :classes UP-TO-DATE
> Task :checkstyleMain UP-TO-DATE
> Task :compileTestJava UP-TO-DATE
> Task :processTestResources UP-TO-DATE
> Task :testClasses UP-TO-DATE
> Task :checkstyleTest UP-TO-DATE

BUILD SUCCESSFUL in 3s
```

정리하면, 이번에 점검한 `boothmap` 서비스/테스트 조합은 대상 범위 기준으로 컴파일 및 체크스타일을 통과했다.

---

## 4. 프롬프트 요구사항별 판정

### 4-1. `BoothMapService.java`

- 중괄호 구조: 이상 없음
- 스트림 `.toList()` 누락: 없음
- `getAuthorizedEvent(eventAdminId, eventId)` 적용:
  - `bulkUpsertBoothMapAreas(...)` 적용됨
  - `updateMappingSnapshot(...)` 적용됨
  - `getBoothMap(...)` 적용됨
  - `upsertEventMap(...)` 적용됨
- `validateEventExists(...)` 잔존: 없음
- 구버전 `validateEventOwnership(eventId)` 잔존: 없음

### 4-2. `BoothMapServiceTest.java`

- 최신 시그니처 반영: 완료
- `tools.jackson` 사용: 완료
- `objectMapper.writeValueAsString(...)` 스텁 타입 정합성: 완료
- private 메서드 직접 참조/삭제된 필드 참조: 없음
- `bulk`, `get`, `upload`, `snapshot` 경로 테스트 연동: 완료

---

## 5. 전체 코드

### 5-1. `be/Freeline/src/main/java/com/freeline/domain/boothmap/service/BoothMapService.java`

```java
package com.freeline.domain.boothmap.service;

import java.math.BigDecimal;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.function.Function;
import java.util.stream.Collectors;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.multipart.MultipartFile;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import com.freeline.common.error.ErrorCode;
import com.freeline.common.file.dto.FileInfo;
import com.freeline.common.file.service.FileService;
import com.freeline.domain.auth.exception.AuthException;
import com.freeline.domain.booth.entity.Booth;
import com.freeline.domain.booth.entity.WaitingStatus;
import com.freeline.domain.booth.exception.BoothException;
import com.freeline.domain.booth.repository.BoothRepository;
import com.freeline.domain.booth.repository.BoothWaitingRepository;
import com.freeline.domain.boothmap.client.AiVisionClient;
import com.freeline.domain.boothmap.dto.request.BoothMapAreaBulkUpsertReqDto;
import com.freeline.domain.boothmap.dto.request.MappingSnapshotUpdateReqDto;
import com.freeline.domain.boothmap.dto.response.BoothAreaDraftDto;
import com.freeline.domain.boothmap.dto.response.BoothMapAreaResDto;
import com.freeline.domain.boothmap.dto.response.BoothMapResDto;
import com.freeline.domain.boothmap.dto.response.EventMapUploadResDto;
import com.freeline.domain.boothmap.entity.BoothMapArea;
import com.freeline.domain.boothmap.entity.EventMap;
import com.freeline.domain.boothmap.repository.BoothMapAreaRepository;
import com.freeline.domain.boothmap.repository.EventMapRepository;
import com.freeline.domain.event.entity.Event;
import com.freeline.domain.event.exception.EventException;
import com.freeline.domain.event.repository.EventRepository;

import tools.jackson.databind.ObjectMapper;

@Slf4j
@Service
@Transactional
@RequiredArgsConstructor
public class BoothMapService {

    private static final String MAP_DIRECTORY = "map";

    private static final List<WaitingStatus> MAP_ACTIVE_WAITING_STATUSES = List.of(
            WaitingStatus.WAITING,
            WaitingStatus.CALLED,
            WaitingStatus.REGISTERED
    );

    private final EventRepository eventRepository;
    private final BoothRepository boothRepository;
    private final BoothWaitingRepository boothWaitingRepository;
    private final EventMapRepository eventMapRepository;
    private final BoothMapAreaRepository boothMapAreaRepository;
    private final FileService fileService;
    private final AiVisionClient aiVisionClient;
    private final ObjectMapper objectMapper;

    @Transactional
    public void bulkUpsertBoothMapAreas(
            final Long eventAdminId,
            final Long eventId,
            final BoothMapAreaBulkUpsertReqDto request
    ) {
        // [LINKAGE_FIXED] All mutating APIs use the shared authorization path.
        getAuthorizedEvent(eventAdminId, eventId);
        final EventMap eventMap = getEventMap(eventId, request.eventMapId());
        validateBoothOwnership(eventId, request);

        boothMapAreaRepository.deleteAllByEventMapId(eventMap.getId());

        // [LINKAGE_FIXED] The stream is terminated with .toList() to materialize the list.
        final List<BoothMapArea> newAreas = request.areas().stream()
                .map(item -> BoothMapArea.builder()
                        .eventMapId(eventMap.getId())
                        .boothId(item.boothId())
                        .xRatio(item.xRatio())
                        .yRatio(item.yRatio())
                        .widthRatio(item.widthRatio())
                        .heightRatio(item.heightRatio())
                        .build())
                .toList();

        boothMapAreaRepository.saveAll(newAreas);
        eventMap.updateMappingSnapshot(null);

        if (!eventMap.isVisible()) {
            eventMapRepository.findFirstByEventIdAndVisibleTrueOrderByIdDesc(eventId)
                    .ifPresent(visibleMap -> visibleMap.update(visibleMap.getImagePath(), false));
            eventMap.update(eventMap.getImagePath(), true);
        }

        log.info("[BoothMap] bulk area save completed {eventId: {}, eventMapId: {}, areaCount: {}}",
                eventId, eventMap.getId(), newAreas.size());
    }

    @Transactional
    public void updateMappingSnapshot(
            final Long eventAdminId,
            final Long eventId,
            final MappingSnapshotUpdateReqDto request
    ) {
        // [LINKAGE_FIXED] Snapshot updates use the same authorization path.
        getAuthorizedEvent(eventAdminId, eventId);
        final EventMap eventMap = getEventMap(eventId, request.eventMapId());

        eventMap.updateMappingSnapshot(request.mappingSnapshot());
        log.info("[BoothMap] mapping snapshot updated {eventId: {}, eventMapId: {}}", eventId, eventMap.getId());
    }

    @Transactional(readOnly = true)
    public BoothMapResDto getBoothMap(final Long eventAdminId, final Long eventId) {
        // [LINKAGE_FIXED] Read APIs also use getAuthorizedEvent(eventAdminId, eventId).
        getAuthorizedEvent(eventAdminId, eventId);

        final EventMap eventMap = eventMapRepository.findFirstByEventIdAndVisibleTrueOrderByIdDesc(eventId)
                .or(() -> eventMapRepository.findFirstByEventIdOrderByIdDesc(eventId))
                .orElseThrow(() -> new EventException(ErrorCode.EVENT_MAP_NOT_FOUND));

        final Map<Long, Booth> boothsById = boothRepository.findAllByEventIdOrderByIdAsc(eventId)
                .stream()
                .collect(Collectors.toMap(Booth::getId, Function.identity()));

        final List<BoothMapAreaResDto> booths = boothMapAreaRepository.findAllByEventMapIdOrderByIdAsc(eventMap.getId())
                .stream()
                .map(area -> toBoothMapAreaResDto(area, boothsById.get(area.getBoothId())))
                .toList();

        return BoothMapResDto.builder()
                .eventId(eventId)
                .eventMapId(eventMap.getId())
                .mapImageUrl(eventMap.getImagePath())
                .mappingSnapshot(eventMap.getMappingSnapshot())
                .booths(booths)
                .build();
    }

    public EventMapUploadResDto upsertEventMap(
            final Long eventAdminId,
            final Long eventId,
            final MultipartFile file,
            final boolean visible
    ) {
        // [LINKAGE_FIXED] Upload APIs also use the same authorization path.
        getAuthorizedEvent(eventAdminId, eventId);
        final FileInfo uploadedFile = fileService.uploadFile(file, MAP_DIRECTORY);

        final EventMap eventMap = eventMapRepository.findFirstByEventIdOrderByIdDesc(eventId)
                .map(existing -> {
                    existing.update(uploadedFile.fileUrl(), visible);
                    return existing;
                })
                .orElseGet(() -> EventMap.builder()
                        .eventId(eventId)
                        .imagePath(uploadedFile.fileUrl())
                        .visible(visible)
                        .build());

        final EventMap saved = eventMapRepository.save(eventMap);
        saved.updateMappingSnapshot(null);

        if (visible) {
            eventMapRepository.findFirstByEventIdAndVisibleTrueOrderByIdDesc(eventId)
                    .filter(visibleMap -> !visibleMap.getId().equals(saved.getId()))
                    .ifPresent(visibleMap -> visibleMap.update(visibleMap.getImagePath(), false));
        }

        List<BoothAreaDraftDto> drafts = Collections.emptyList();
        try {
            final AiVisionClient.AiAnalysisResult aiResult = aiVisionClient.analyzeMapImage(saved.getImagePath());
            drafts = convertToRatioDrafts(aiResult);
            log.info("[BoothMap] AI analysis completed {draftCount: {}}", drafts.size());

            if (!drafts.isEmpty()) {
                final String snapshotJson = objectMapper.writeValueAsString(Map.of("areas", drafts));
                saved.updateMappingSnapshot(snapshotJson);
                eventMapRepository.save(saved);
            }
        } catch (Exception e) {
            log.error("[BoothMap] AI image analysis failed but upload succeeded {eventMapId: {}}", saved.getId(), e);
        }

        log.info("[BoothMap] event map upload completed {eventMapId: {}, eventId: {}, visible: {}}",
                saved.getId(), saved.getEventId(), saved.isVisible());

        return EventMapUploadResDto.builder()
                .eventMapId(saved.getId())
                .eventId(saved.getEventId())
                .imagePath(saved.getImagePath())
                .isVisible(saved.isVisible())
                .drafts(drafts)
                .build();
    }

    private List<BoothAreaDraftDto> convertToRatioDrafts(final AiVisionClient.AiAnalysisResult aiResult) {
        final BigDecimal imageWidth = BigDecimal.valueOf(aiResult.imageWidth());
        final BigDecimal imageHeight = BigDecimal.valueOf(aiResult.imageHeight());

        if (imageWidth.compareTo(BigDecimal.ZERO) <= 0 || imageHeight.compareTo(BigDecimal.ZERO) <= 0) {
            return Collections.emptyList();
        }

        return aiResult.booths().stream().map(rect -> {
            final BigDecimal xRatio = BigDecimal.valueOf(rect.x()).divide(imageWidth, 4, java.math.RoundingMode.HALF_UP);
            final BigDecimal yRatio = BigDecimal.valueOf(rect.y()).divide(imageHeight, 4, java.math.RoundingMode.HALF_UP);
            final BigDecimal widthRatio = BigDecimal.valueOf(rect.width())
                    .divide(imageWidth, 4, java.math.RoundingMode.HALF_UP);
            final BigDecimal heightRatio = BigDecimal.valueOf(rect.height())
                    .divide(imageHeight, 4, java.math.RoundingMode.HALF_UP);

            return BoothAreaDraftDto.builder()
                    .xRatio(xRatio)
                    .yRatio(yRatio)
                    .widthRatio(widthRatio)
                    .heightRatio(heightRatio)
                    .build();
        }).toList();
    }

    private BoothMapAreaResDto toBoothMapAreaResDto(final BoothMapArea area, final Booth booth) {
        if (booth == null) {
            throw new BoothException(ErrorCode.BOOTH_NOT_FOUND);
        }

        final long waitingCount = boothWaitingRepository.countByBoothIdAndStatusIn(booth.getId(), MAP_ACTIVE_WAITING_STATUSES);

        return BoothMapAreaResDto.builder()
                .areaId(area.getId())
                .boothId(booth.getId())
                .boothName(booth.getName())
                .locationCode(booth.getLocationCode())
                .waitingCount(waitingCount)
                .isEmergencyClosed(booth.isEmergencyClosed())
                .xRatio(area.getXRatio())
                .yRatio(area.getYRatio())
                .widthRatio(area.getWidthRatio())
                .heightRatio(area.getHeightRatio())
                .build();
    }

    private Event getAuthorizedEvent(final Long eventAdminId, final Long eventId) {
        final Event event = eventRepository.findById(eventId)
                .orElseThrow(() -> new EventException(ErrorCode.EVENT_NOT_FOUND));

        // [LINKAGE_FIXED] Legacy validateEventExists / validateEventOwnership(eventId) flows are replaced here.
        validateEventOwnership(eventAdminId, event);
        return event;
    }

    private EventMap getEventMap(final Long eventId, final Long eventMapId) {
        final EventMap eventMap = eventMapRepository.findById(eventMapId)
                .orElseThrow(() -> new EventException(ErrorCode.EVENT_MAP_NOT_FOUND));

        if (!eventMap.getEventId().equals(eventId)) {
            throw new BoothException(ErrorCode.BOOTH_EVENT_MISMATCH);
        }

        return eventMap;
    }

    private void validateEventOwnership(final Long eventAdminId, final Event event) {
        if (!event.getEventAdminId().equals(eventAdminId)) {
            throw new AuthException(ErrorCode.ACCESS_DENIED);
        }
    }

    private void validateBoothOwnership(final Long eventId, final BoothMapAreaBulkUpsertReqDto request) {
        final List<Long> boothIds = request.areas().stream()
                .map(BoothMapAreaBulkUpsertReqDto.AreaItem::boothId)
                .distinct()
                .toList();

        final long matchedCount = boothRepository.countByIdInAndEventId(boothIds, eventId);
        if (matchedCount != boothIds.size()) {
            throw new BoothException(ErrorCode.BOOTH_EVENT_MISMATCH);
        }
    }
}
```

### 5-2. `be/Freeline/src/test/java/com/freeline/domain/boothmap/service/BoothMapServiceTest.java`

```java
package com.freeline.domain.boothmap.service;

import java.math.BigDecimal;
import java.time.LocalTime;
import java.util.List;
import java.util.Map;
import java.util.Optional;

import org.assertj.core.api.Assertions;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentMatchers;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.Mockito;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.web.multipart.MultipartFile;

import com.freeline.common.error.ErrorCode;
import com.freeline.common.error.exception.BusinessException;
import com.freeline.common.file.dto.FileInfo;
import com.freeline.common.file.service.FileService;
import com.freeline.domain.auth.exception.AuthException;
import com.freeline.domain.booth.entity.Booth;
import com.freeline.domain.booth.entity.WaitingStatus;
import com.freeline.domain.booth.exception.BoothException;
import com.freeline.domain.booth.repository.BoothRepository;
import com.freeline.domain.booth.repository.BoothWaitingRepository;
import com.freeline.domain.boothmap.client.AiVisionClient;
import com.freeline.domain.boothmap.dto.request.BoothMapAreaBulkUpsertReqDto;
import com.freeline.domain.boothmap.dto.request.MappingSnapshotUpdateReqDto;
import com.freeline.domain.boothmap.dto.response.BoothMapResDto;
import com.freeline.domain.boothmap.dto.response.EventMapUploadResDto;
import com.freeline.domain.boothmap.entity.BoothMapArea;
import com.freeline.domain.boothmap.entity.EventMap;
import com.freeline.domain.boothmap.repository.BoothMapAreaRepository;
import com.freeline.domain.boothmap.repository.EventMapRepository;
import com.freeline.domain.event.entity.Event;
import com.freeline.domain.event.exception.EventException;
import com.freeline.domain.event.repository.EventRepository;

import tools.jackson.databind.ObjectMapper;

@ExtendWith(MockitoExtension.class)
class BoothMapServiceTest {

    private static final Long EVENT_ADMIN_ID = 1L;
    private static final Long EVENT_ID = 5L;
    private static final Long EVENT_MAP_ID = 10L;

    @Mock
    private EventRepository eventRepository;

    @Mock
    private BoothRepository boothRepository;

    @Mock
    private BoothWaitingRepository boothWaitingRepository;

    @Mock
    private EventMapRepository eventMapRepository;

    @Mock
    private BoothMapAreaRepository boothMapAreaRepository;

    @Mock
    private FileService fileService;

    @Mock
    private AiVisionClient aiVisionClient;

    @Mock
    private ObjectMapper objectMapper;

    @Mock
    private MultipartFile multipartFile;

    @InjectMocks
    private BoothMapService boothMapService;

    @Test
    void bulkUpsertBoothMapAreas_succeeds_whenOwnerAndBoothOwnershipMatch() {
        final EventMap eventMap = EventMap.builder()
                .id(EVENT_MAP_ID)
                .eventId(EVENT_ID)
                .imagePath("https://storage.example.com/map_v1.png")
                .visible(false)
                .mappingSnapshot("{\"areas\":[{\"xRatio\":0.1}]}")
                .build();

        final EventMap existingVisibleMap = EventMap.builder()
                .id(9L)
                .eventId(EVENT_ID)
                .visible(true)
                .build();

        final BoothMapAreaBulkUpsertReqDto request = createBulkRequest();

        Mockito.when(eventRepository.findById(EVENT_ID)).thenReturn(Optional.of(createEvent(EVENT_ADMIN_ID)));
        Mockito.when(eventMapRepository.findById(EVENT_MAP_ID)).thenReturn(Optional.of(eventMap));
        Mockito.when(boothRepository.countByIdInAndEventId(List.of(101L, 102L), EVENT_ID)).thenReturn(2L);
        Mockito.when(eventMapRepository.findFirstByEventIdAndVisibleTrueOrderByIdDesc(EVENT_ID))
                .thenReturn(Optional.of(existingVisibleMap));

        // [LINKAGE_FIXED] Test matches bulkUpsertBoothMapAreas(eventAdminId, eventId, request).
        boothMapService.bulkUpsertBoothMapAreas(EVENT_ADMIN_ID, EVENT_ID, request);

        Mockito.verify(boothMapAreaRepository).deleteAllByEventMapId(EVENT_MAP_ID);
        Mockito.verify(boothMapAreaRepository).saveAll(ArgumentMatchers.anyList());
        Assertions.assertThat(existingVisibleMap.isVisible()).isFalse();
        Assertions.assertThat(eventMap.isVisible()).isTrue();
        Assertions.assertThat(eventMap.getMappingSnapshot()).isNull();
    }

    @Test
    void bulkUpsertBoothMapAreas_fails_whenRequesterIsNotOwner() {
        final BoothMapAreaBulkUpsertReqDto request = createBulkRequest();

        Mockito.when(eventRepository.findById(EVENT_ID)).thenReturn(Optional.of(createEvent(999L)));

        Assertions.assertThatThrownBy(() -> boothMapService.bulkUpsertBoothMapAreas(EVENT_ADMIN_ID, EVENT_ID, request))
                .isInstanceOf(AuthException.class)
                .satisfies(exception -> assertErrorCode(exception, ErrorCode.ACCESS_DENIED));
    }

    @Test
    void bulkUpsertBoothMapAreas_fails_whenBoothBelongsToAnotherEvent() {
        final EventMap eventMap = EventMap.builder()
                .id(EVENT_MAP_ID)
                .eventId(EVENT_ID)
                .imagePath("https://storage.example.com/map_v1.png")
                .visible(true)
                .build();

        final BoothMapAreaBulkUpsertReqDto request = createBulkRequest();

        Mockito.when(eventRepository.findById(EVENT_ID)).thenReturn(Optional.of(createEvent(EVENT_ADMIN_ID)));
        Mockito.when(eventMapRepository.findById(EVENT_MAP_ID)).thenReturn(Optional.of(eventMap));
        Mockito.when(boothRepository.countByIdInAndEventId(List.of(101L, 102L), EVENT_ID)).thenReturn(1L);

        Assertions.assertThatThrownBy(() -> boothMapService.bulkUpsertBoothMapAreas(EVENT_ADMIN_ID, EVENT_ID, request))
                .isInstanceOf(BoothException.class)
                .satisfies(exception -> assertErrorCode(exception, ErrorCode.BOOTH_EVENT_MISMATCH));
    }

    @Test
    void updateMappingSnapshot_updatesSnapshotAfterAuthorization() {
        final EventMap eventMap = EventMap.builder()
                .id(EVENT_MAP_ID)
                .eventId(EVENT_ID)
                .imagePath("https://storage.example.com/map_v1.png")
                .visible(true)
                .mappingSnapshot("{\"areas\":[]}")
                .build();

        final MappingSnapshotUpdateReqDto request = MappingSnapshotUpdateReqDto.builder()
                .eventMapId(EVENT_MAP_ID)
                .mappingSnapshot("{\"areas\":[{\"xRatio\":0.5}]}")
                .build();

        Mockito.when(eventRepository.findById(EVENT_ID)).thenReturn(Optional.of(createEvent(EVENT_ADMIN_ID)));
        Mockito.when(eventMapRepository.findById(EVENT_MAP_ID)).thenReturn(Optional.of(eventMap));

        // [LINKAGE_FIXED] Test matches updateMappingSnapshot(eventAdminId, eventId, request).
        boothMapService.updateMappingSnapshot(EVENT_ADMIN_ID, EVENT_ID, request);

        Assertions.assertThat(eventMap.getMappingSnapshot()).isEqualTo("{\"areas\":[{\"xRatio\":0.5}]}");
    }

    @Test
    void upsertEventMap_usesToolsJacksonMockingAndStoresAiDrafts() throws Exception {
        final EventMap eventMap = EventMap.builder()
                .id(EVENT_MAP_ID)
                .eventId(EVENT_ID)
                .imagePath("https://storage.example.com/map_old.png")
                .visible(false)
                .mappingSnapshot("{\"areas\":[]}")
                .build();

        final FileInfo uploadedFile = FileInfo.builder()
                .originalFilename("map.png")
                .fileUrl("https://storage.example.com/map_new.png")
                .objectKey("map/object-key")
                .fileSize(1024L)
                .contentType("image/png")
                .build();

        final AiVisionClient.AiAnalysisResult aiResult = new AiVisionClient.AiAnalysisResult(
                1000,
                500,
                List.of(new AiVisionClient.AiBoothRect(100, 50, 300, 100))
        );

        Mockito.when(eventRepository.findById(EVENT_ID)).thenReturn(Optional.of(createEvent(EVENT_ADMIN_ID)));
        Mockito.when(fileService.uploadFile(multipartFile, "map")).thenReturn(uploadedFile);
        Mockito.when(eventMapRepository.findFirstByEventIdOrderByIdDesc(EVENT_ID)).thenReturn(Optional.of(eventMap));
        Mockito.when(eventMapRepository.save(ArgumentMatchers.any(EventMap.class)))
                .thenAnswer(invocation -> invocation.getArgument(0));
        Mockito.when(eventMapRepository.findFirstByEventIdAndVisibleTrueOrderByIdDesc(EVENT_ID))
                .thenReturn(Optional.empty());
        Mockito.when(aiVisionClient.analyzeMapImage("https://storage.example.com/map_new.png")).thenReturn(aiResult);
        Mockito.when(objectMapper.writeValueAsString(ArgumentMatchers.<Map<String, Object>>any()))
                .thenReturn("{\"areas\":[{\"xRatio\":0.1000}]}");

        // [LINKAGE_FIXED] Test matches upsertEventMap(eventAdminId, eventId, file, visible).
        final EventMapUploadResDto result = boothMapService.upsertEventMap(EVENT_ADMIN_ID, EVENT_ID, multipartFile, true);

        Assertions.assertThat(result.eventMapId()).isEqualTo(EVENT_MAP_ID);
        Assertions.assertThat(result.eventId()).isEqualTo(EVENT_ID);
        Assertions.assertThat(result.imagePath()).isEqualTo("https://storage.example.com/map_new.png");
        Assertions.assertThat(result.isVisible()).isTrue();
        Assertions.assertThat(result.drafts()).hasSize(1);
        Assertions.assertThat(result.drafts().get(0).xRatio()).isEqualByComparingTo("0.1000");
        Assertions.assertThat(result.drafts().get(0).yRatio()).isEqualByComparingTo("0.1000");
        Assertions.assertThat(result.drafts().get(0).widthRatio()).isEqualByComparingTo("0.3000");
        Assertions.assertThat(result.drafts().get(0).heightRatio()).isEqualByComparingTo("0.2000");
        Assertions.assertThat(eventMap.getMappingSnapshot()).isEqualTo("{\"areas\":[{\"xRatio\":0.1000}]}");
        Assertions.assertThat(eventMap.isVisible()).isTrue();
        Mockito.verify(objectMapper).writeValueAsString(ArgumentMatchers.<Map<String, Object>>any());
    }

    @Test
    void getBoothMap_returnsSnapshotWithBooths() {
        final EventMap eventMap = EventMap.builder()
                .id(EVENT_MAP_ID)
                .eventId(EVENT_ID)
                .imagePath("https://storage.example.com/map_v1.png")
                .visible(true)
                .mappingSnapshot("{\"areas\":[{\"xRatio\":0.1}]}")
                .build();

        final Booth booth = Booth.builder()
                .id(101L)
                .eventId(EVENT_ID)
                .name("A-1 Art Hall")
                .locationCode("A-03")
                .openTime(LocalTime.of(10, 0))
                .closeTime(LocalTime.of(18, 0))
                .emergencyClosed(false)
                .build();

        final BoothMapArea area = BoothMapArea.builder()
                .id(1L)
                .eventMapId(EVENT_MAP_ID)
                .boothId(101L)
                .xRatio(new BigDecimal("0.1050"))
                .yRatio(new BigDecimal("0.2000"))
                .widthRatio(new BigDecimal("0.1450"))
                .heightRatio(new BigDecimal("0.1550"))
                .build();

        Mockito.when(eventRepository.findById(EVENT_ID)).thenReturn(Optional.of(createEvent(EVENT_ADMIN_ID)));
        Mockito.when(eventMapRepository.findFirstByEventIdAndVisibleTrueOrderByIdDesc(EVENT_ID)).thenReturn(Optional.of(eventMap));
        Mockito.when(boothRepository.findAllByEventIdOrderByIdAsc(EVENT_ID)).thenReturn(List.of(booth));
        Mockito.when(boothMapAreaRepository.findAllByEventMapIdOrderByIdAsc(EVENT_MAP_ID)).thenReturn(List.of(area));
        Mockito.when(boothWaitingRepository.countByBoothIdAndStatusIn(
                101L,
                List.of(WaitingStatus.WAITING, WaitingStatus.CALLED, WaitingStatus.REGISTERED)
        )).thenReturn(12L);

        // [LINKAGE_FIXED] Test matches getBoothMap(eventAdminId, eventId).
        final BoothMapResDto result = boothMapService.getBoothMap(EVENT_ADMIN_ID, EVENT_ID);

        Assertions.assertThat(result.eventId()).isEqualTo(EVENT_ID);
        Assertions.assertThat(result.eventMapId()).isEqualTo(EVENT_MAP_ID);
        Assertions.assertThat(result.mappingSnapshot()).isEqualTo("{\"areas\":[{\"xRatio\":0.1}]}");
        Assertions.assertThat(result.booths()).hasSize(1);
        Assertions.assertThat(result.booths().get(0).boothId()).isEqualTo(101L);
    }

    @Test
    void getBoothMap_fails_whenEventDoesNotExist() {
        Mockito.when(eventRepository.findById(EVENT_ID)).thenReturn(Optional.empty());

        Assertions.assertThatThrownBy(() -> boothMapService.getBoothMap(EVENT_ADMIN_ID, EVENT_ID))
                .isInstanceOf(EventException.class)
                .satisfies(exception -> assertErrorCode(exception, ErrorCode.EVENT_NOT_FOUND));
    }

    private BoothMapAreaBulkUpsertReqDto createBulkRequest() {
        return BoothMapAreaBulkUpsertReqDto.builder()
                .eventMapId(EVENT_MAP_ID)
                .areas(List.of(
                        BoothMapAreaBulkUpsertReqDto.AreaItem.builder()
                                .boothId(101L)
                                .xRatio(new BigDecimal("0.1000"))
                                .yRatio(new BigDecimal("0.2000"))
                                .widthRatio(new BigDecimal("0.1500"))
                                .heightRatio(new BigDecimal("0.1500"))
                                .build(),
                        BoothMapAreaBulkUpsertReqDto.AreaItem.builder()
                                .boothId(102L)
                                .xRatio(new BigDecimal("0.3000"))
                                .yRatio(new BigDecimal("0.4000"))
                                .widthRatio(new BigDecimal("0.2000"))
                                .heightRatio(new BigDecimal("0.2000"))
                                .build()
                ))
                .build();
    }

    private Event createEvent(final Long ownerId) {
        return Event.builder()
                .id(EVENT_ID)
                .eventAdminId(ownerId)
                .build();
    }

    private void assertErrorCode(final Throwable exception, final ErrorCode errorCode) {
        Assertions.assertThat(exception).isInstanceOf(BusinessException.class);
        Assertions.assertThat(((BusinessException) exception).getErrorCode()).isEqualTo(errorCode);
    }
}
```

---

## 6. 최종 요약

이번 `prompt78` 작업에서 실제로 의미 있게 보강한 부분은 테스트 파일이다.

기존에는 `BoothMapService`의 최신 시그니처 변경을 일부 케이스만 따라가고 있었고, `upload` / `snapshot` 경로에 대한 서비스-테스트 연동 검증이 부족했다. 이번 수정으로 다음이 명확해졌다.

1. `bulk`, `get`, `upload`, `snapshot` 네 경로 모두 최신 시그니처 기준으로 테스트가 연결된다.
2. `tools.jackson` 기반 `ObjectMapper` 모킹 정합성이 명확해졌다.
3. `BoothMapService.java`는 구조적으로 이미 안정적이었고, 요구된 연동 포인트는 주석으로 식별 가능하게 정리됐다.
4. 대상 테스트와 체크스타일은 실제 Gradle 실행으로 통과를 확인했다.

따라서 현재 `boothmap` 범위의 서비스/테스트 연동은 `prompt78`이 요구한 수준으로 정리되었다고 판단한다.
