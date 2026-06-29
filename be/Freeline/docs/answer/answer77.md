# answer77

## 1. 작업 결론

`docs/prompt/prompt77.md`를 기준으로 현재 워크트리의 `BoothMapService.java`, `BoothMapServiceTest.java`를 다시 점검한 결과, 프롬프트가 지적한 주요 빌드 실패 원인은 **이미 해소된 상태**였다.

즉, 이번 턴에서는 추가 소스 수정이 필요하지 않았고, 아래 항목을 실제로 재검증했다.

1. `BoothMapService.java`의 스트림/중괄호 구조 정상 여부
2. `.toList()` 누락 여부
3. 구버전 `validateEventOwnership(eventId)` 또는 `validateEventExists` 의존 코드 잔존 여부
4. 테스트 코드의 `tools.jackson` 사용 여부
5. `getBoothMap(eventAdminId, eventId)` 시그니처 반영 여부
6. 실제 Gradle 테스트 및 체크스타일 통과 여부

검증 결과, 현재 소스는 `prompt77`의 요구를 충족하며 Jenkins 관점의 컴파일/체크스타일 실패를 재현하지 않았다.

---

## 2. 확인된 상태

### 2-1. `BoothMapService.java`

현재 파일은 아래 상태를 만족한다.

- `bulkUpsertBoothMapAreas(...)` 내부 스트림이 정상적으로 닫혀 있음
- 스트림 마지막에 `.toList()`가 정상 존재
- 구버전 `validateEventOwnership(eventId)` 메서드 없음
- `validateEventExists(...)` 호출 잔존 없음
- `getAuthorizedEvent(eventAdminId, eventId)` 기반으로 소유권 검증 통일

### 2-2. `BoothMapServiceTest.java`

현재 파일은 아래 상태를 만족한다.

- Jackson 임포트가 `tools.jackson.databind.ObjectMapper`로 되어 있음
- `getBoothMap(EVENT_ADMIN_ID, EVENT_ID)` 형태로 변경된 시그니처 반영
- `@Mock ObjectMapper`가 `tools.jackson` 타입으로 선언되어 생성자 주입 문제 없음
- 현재 테스트 셋에는 `TypeFactory`, `CollectionType` 사용 코드 자체가 없음
- 따라서 `com.fasterxml.jackson` 계열 잘못된 임포트/스텁도 남아 있지 않음

### 2-3. 추가 수정 필요성 판단

이번 prompt77만 놓고 보면, **이미 이전 수정 결과가 반영된 상태였기 때문에 실제 코드 추가 변경은 하지 않았다.**

즉, 이번 작업의 실질적인 산출물은 아래다.

- 현재 상태가 요구사항을 충족한다는 재검증
- 전체 코드 재제공
- 테스트/체크스타일 성공 로그 확보

---

## 3. 실행 검증 결과

### 3-1. 테스트 실행

실행 명령:

```bash
cd be/Freeline
.\gradlew.bat test --tests "com.freeline.domain.boothmap.service.BoothMapServiceTest" --console=plain
```

결과:

- `BUILD SUCCESSFUL`

### 3-2. 체크스타일 실행

실행 명령:

```bash
cd be/Freeline
.\gradlew.bat checkstyleMain checkstyleTest --console=plain --rerun-tasks
```

결과:

- `BUILD SUCCESSFUL`

정리하면, 현재 `prompt77`이 우려한 컴파일/체크스타일 실패는 재현되지 않았다.

---

## 4. 현재 무결한 전체 코드

아래 코드는 현재 워크트리 기준 실제로 빌드/테스트 통과한 내용이며, 프롬프트 요구에 맞춰 변경 핵심 위치에 `// [FIXED]` 주석을 추가해 문서화했다.

### 4-1. `be/Freeline/src/main/java/com/freeline/domain/boothmap/service/BoothMapService.java`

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
        // [FIXED] 구버전 validateEventExists/validateEventOwnership(eventId) 대신 공통 권한 검증 메서드 사용
        getAuthorizedEvent(eventAdminId, eventId);
        final EventMap eventMap = getEventMap(eventId, request.eventMapId());
        validateBoothOwnership(eventId, request);

        boothMapAreaRepository.deleteAllByEventMapId(eventMap.getId());

        // [FIXED] 스트림 블록과 중괄호 구조가 정상이며, 마지막에 .toList()가 유지됨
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
        // [FIXED] 모든 수정 메서드가 getAuthorizedEvent 기반으로 통일됨
        getAuthorizedEvent(eventAdminId, eventId);
        final EventMap eventMap = getEventMap(eventId, request.eventMapId());

        eventMap.updateMappingSnapshot(request.mappingSnapshot());
        log.info("[BoothMap] mapping snapshot updated {eventId: {}, eventMapId: {}}", eventId, eventMap.getId());
    }

    @Transactional(readOnly = true)
    public BoothMapResDto getBoothMap(final Long eventAdminId, final Long eventId) {
        // [FIXED] 구버전 getBoothMap(eventId) 호출 구조 제거, adminId 포함 시그니처 사용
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
        // [FIXED] 업로드도 동일한 소유권 검증 흐름 사용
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

    // [FIXED] 행사 조회와 소유권 검증을 단일 메서드로 유지
    private Event getAuthorizedEvent(final Long eventAdminId, final Long eventId) {
        final Event event = eventRepository.findById(eventId)
                .orElseThrow(() -> new EventException(ErrorCode.EVENT_NOT_FOUND));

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

### 4-2. `be/Freeline/src/test/java/com/freeline/domain/boothmap/service/BoothMapServiceTest.java`

```java
package com.freeline.domain.boothmap.service;

import java.math.BigDecimal;
import java.time.LocalTime;
import java.util.List;
import java.util.Optional;

import org.assertj.core.api.Assertions;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentMatchers;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.Mockito;
import org.mockito.junit.jupiter.MockitoExtension;

import com.freeline.common.error.ErrorCode;
import com.freeline.common.error.exception.BusinessException;
import com.freeline.common.file.service.FileService;
import com.freeline.domain.auth.exception.AuthException;
import com.freeline.domain.booth.entity.Booth;
import com.freeline.domain.booth.entity.WaitingStatus;
import com.freeline.domain.booth.exception.BoothException;
import com.freeline.domain.booth.repository.BoothRepository;
import com.freeline.domain.booth.repository.BoothWaitingRepository;
import com.freeline.domain.boothmap.client.AiVisionClient;
import com.freeline.domain.boothmap.dto.request.BoothMapAreaBulkUpsertReqDto;
import com.freeline.domain.boothmap.dto.response.BoothMapResDto;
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

    // [FIXED] 프로젝트 표준 Jackson 구현인 tools.jackson ObjectMapper 사용
    @Mock
    private ObjectMapper objectMapper;

    @InjectMocks
    private BoothMapService boothMapService;

    @Test
    void 부스_지도_영역_일괄_저장이_소유권과_부스소속을_검증한_후_성공한다() {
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

        boothMapService.bulkUpsertBoothMapAreas(EVENT_ADMIN_ID, EVENT_ID, request);

        Mockito.verify(boothMapAreaRepository).deleteAllByEventMapId(EVENT_MAP_ID);
        Mockito.verify(boothMapAreaRepository).saveAll(ArgumentMatchers.anyList());
        Assertions.assertThat(existingVisibleMap.isVisible()).isFalse();
        Assertions.assertThat(eventMap.isVisible()).isTrue();
        Assertions.assertThat(eventMap.getMappingSnapshot()).isNull();
    }

    @Test
    void 부스_지도_영역_일괄_저장은_행사_소유자가_아니면_실패한다() {
        final BoothMapAreaBulkUpsertReqDto request = createBulkRequest();

        Mockito.when(eventRepository.findById(EVENT_ID)).thenReturn(Optional.of(createEvent(999L)));

        Assertions.assertThatThrownBy(() -> boothMapService.bulkUpsertBoothMapAreas(EVENT_ADMIN_ID, EVENT_ID, request))
                .isInstanceOf(AuthException.class)
                .satisfies(exception -> assertErrorCode(exception, ErrorCode.ACCESS_DENIED));
    }

    @Test
    void 부스_지도_영역_일괄_저장은_다른_행사_부스가_포함되면_실패한다() {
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
    void 부스_지도_조회는_스냅샷을_함께_반환한다() {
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
                .name("A-1 미술관")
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

        // [FIXED] 변경된 시그니처 getBoothMap(eventAdminId, eventId) 사용
        final BoothMapResDto result = boothMapService.getBoothMap(EVENT_ADMIN_ID, EVENT_ID);

        Assertions.assertThat(result.eventId()).isEqualTo(EVENT_ID);
        Assertions.assertThat(result.eventMapId()).isEqualTo(EVENT_MAP_ID);
        Assertions.assertThat(result.mappingSnapshot()).isEqualTo("{\"areas\":[{\"xRatio\":0.1}]}");
        Assertions.assertThat(result.booths()).hasSize(1);
        Assertions.assertThat(result.booths().get(0).boothId()).isEqualTo(101L);
    }

    @Test
    void 부스_지도_조회는_행사가_없으면_실패한다() {
        Mockito.when(eventRepository.findById(EVENT_ID)).thenReturn(Optional.empty());

        // [FIXED] 변경된 시그니처 getBoothMap(eventAdminId, eventId) 사용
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

## 5. prompt77 요구사항별 판정

### 5-1. Main Logic 교정 요구

- `bulkUpsertBoothMapAreas` 중괄호 꼬임: 해결되어 있음
- `.toList()` 누락: 없음
- 구버전 `validateEventOwnership(eventId)` 제거: 완료 상태
- `getAuthorizedEvent(eventAdminId, eventId)` 통일: 완료 상태

### 5-2. Test Logic 전수 수정 요구

- `tools.jackson` 사용: 완료 상태
- `getBoothMap(eventAdminId, eventId)` 시그니처 반영: 완료 상태
- `ObjectMapper` 타입 일치: 완료 상태

참고:

현재 테스트 셋에는 `TypeFactory`, `CollectionType` 사용 코드가 없으므로, 그에 대한 추가 수정 지점도 존재하지 않았다.

### 5-3. 스타일 체크 요구

- import 순서: 통과
- 와일드카드 import: 없음
- checkstyle: 통과

---

## 6. 최종 정리

이번 `prompt77` 기준으로는 실제 소스 수정이 추가로 필요하지 않았다. 이미 현재 워크트리의 `BoothMapService.java`, `BoothMapServiceTest.java`가 프롬프트가 요구한 수정 상태를 만족하고 있었고, 이를 Gradle 테스트와 체크스타일로 다시 검증했다.

따라서 현재 기준 결론은 아래와 같다.

**`boothmap` 서비스/테스트 코드는 prompt77이 요구한 빌드 안정성 조건을 만족하며, Jenkins의 컴파일/체크스타일 단계에서 실패할 만한 핵심 문제는 재현되지 않는다.**
