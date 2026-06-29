# answer76

## 1. 작업 개요

`docs/prompt/prompt76.md`의 요구사항에 따라 부스 지도 기능의 백엔드 보안/소유권 검증, 조회 DTO 확장, 벌크 저장 정합성 검증, 프론트 상태 복원 연동을 실제 코드에 반영했다.

이번 작업에서 처리한 핵심은 아래 4가지다.

1. `BoothMapController` 4개 API에 `@PreAuthorize("hasRole('EVENT_ADMIN')")` 적용
2. `BoothMapService`에서 행사 소유권 검증과 부스 소속 검증 추가
3. `BoothMapResDto`에 `mappingSnapshot` 추가 및 조회 응답에 포함
4. `fe/freeline-super/src/app/events/[eventId]/page.tsx`에서 `mappingSnapshot` 복원 로직 구현

추가로, 새로고침/재진입 시 오래된 draft가 남지 않도록 다음 보정도 함께 적용했다.

- 새 지도 업로드 시 기존 `mappingSnapshot` 초기화
- 최종 벌크 저장 성공 시 `mappingSnapshot` 초기화
- 업로드 직후 AI draft는 `{ "areas": [...] }` 구조로 저장
- 프론트는 과거 배열 형태 스냅샷과 현재 객체 형태 스냅샷을 모두 복원 가능하도록 처리

---

## 2. 실제 수정 파일

- `be/Freeline/src/main/java/com/freeline/domain/boothmap/controller/BoothMapController.java`
- `be/Freeline/src/main/java/com/freeline/domain/boothmap/service/BoothMapService.java`
- `be/Freeline/src/main/java/com/freeline/domain/boothmap/dto/response/BoothMapResDto.java`
- `be/Freeline/src/main/java/com/freeline/domain/boothmap/dto/request/BoothMapAreaBulkUpsertReqDto.java`
- `be/Freeline/src/main/java/com/freeline/domain/booth/repository/BoothRepository.java`
- `be/Freeline/src/test/java/com/freeline/domain/boothmap/service/BoothMapServiceTest.java`
- `fe/freeline-super/src/lib/api/boothMap.ts`
- `fe/freeline-super/src/app/events/[eventId]/page.tsx`

---

## 3. 백엔드 전체 코드

### 3-1. `BoothMapController.java`

```java
package com.freeline.domain.boothmap.controller;

import jakarta.validation.Valid;

import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RequestPart;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;

import lombok.RequiredArgsConstructor;

import com.freeline.common.response.BaseResponse;
import com.freeline.common.util.ResponseUtils;
import com.freeline.domain.boothmap.dto.request.BoothMapAreaBulkUpsertReqDto;
import com.freeline.domain.boothmap.dto.request.MappingSnapshotUpdateReqDto;
import com.freeline.domain.boothmap.dto.response.BoothMapResDto;
import com.freeline.domain.boothmap.dto.response.EventMapUploadResDto;
import com.freeline.domain.boothmap.service.BoothMapService;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;

@Tag(name = "BoothMap", description = "Booth map APIs")
@RestController
@RequestMapping("/api/v1/boothmaps")
@RequiredArgsConstructor
public class BoothMapController {

    private final BoothMapService boothMapService;

    // [NEW] EVENT_ADMIN 권한 강제 + 인증 객체에서 adminId 추출
    @Operation(summary = "Upload event map image", description = "Uploads a map image and returns AI analyzed draft boxes.")
    @PreAuthorize("hasRole('EVENT_ADMIN')")
    @PostMapping(value = "/events/{eventId}/image", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<BaseResponse<EventMapUploadResDto>> upsertEventMap(
            final Authentication authentication,
            @PathVariable final Long eventId,
            @RequestPart("file") final MultipartFile file,
            @RequestParam(defaultValue = "true") final Boolean isVisible
    ) {
        final EventMapUploadResDto response = boothMapService.upsertEventMap(
                extractId(authentication),
                eventId,
                file,
                Boolean.TRUE.equals(isVisible)
        );
        return ResponseUtils.ok(response);
    }

    // [NEW] 조회 API도 EVENT_ADMIN 권한과 행사 소유권 검증 흐름으로 통일
    @Operation(summary = "Get booth map", description = "Returns the map image, confirmed booth areas, and mapping snapshot.")
    @PreAuthorize("hasRole('EVENT_ADMIN')")
    @GetMapping("/events/{eventId}")
    public ResponseEntity<BaseResponse<BoothMapResDto>> getBoothMap(
            final Authentication authentication,
            @PathVariable final Long eventId
    ) {
        final BoothMapResDto response = boothMapService.getBoothMap(extractId(authentication), eventId);
        return ResponseUtils.ok(response);
    }

    // [NEW] snapshot 저장도 인증 사용자 기준으로 행사 소유권 검증
    @Operation(summary = "Save mapping snapshot", description = "Stores the in-progress booth mapping snapshot.")
    @PreAuthorize("hasRole('EVENT_ADMIN')")
    @PutMapping("/events/{eventId}/snapshot")
    public ResponseEntity<BaseResponse<Void>> saveMappingSnapshot(
            final Authentication authentication,
            @PathVariable final Long eventId,
            @Valid @RequestBody final MappingSnapshotUpdateReqDto request
    ) {
        boothMapService.updateMappingSnapshot(extractId(authentication), eventId, request);
        return ResponseUtils.ok(null);
    }

    // [NEW] 벌크 저장도 인증 사용자 기준으로 행사 소유권 검증
    @Operation(summary = "Bulk save booth areas", description = "Saves all booth areas for the selected event map.")
    @PreAuthorize("hasRole('EVENT_ADMIN')")
    @PutMapping("/events/{eventId}/areas/bulk")
    public ResponseEntity<BaseResponse<Void>> bulkUpsertBoothMapAreas(
            final Authentication authentication,
            @PathVariable final Long eventId,
            @Valid @RequestBody final BoothMapAreaBulkUpsertReqDto request
    ) {
        boothMapService.bulkUpsertBoothMapAreas(extractId(authentication), eventId, request);
        return ResponseUtils.ok(null);
    }

    // [NEW] EventController 패턴과 동일하게 인증 subject를 Long ID로 변환
    private Long extractId(final Authentication authentication) {
        return Long.valueOf(authentication.getName());
    }
}
```

### 3-2. `BoothMapService.java`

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
        // [NEW] 요청 사용자가 실제 행사 소유자인지 검증
        getAuthorizedEvent(eventAdminId, eventId);

        // [NEW] path eventId와 request.eventMapId가 같은 행사에 속하는지 검증
        final EventMap eventMap = getEventMap(eventId, request.eventMapId());

        // [NEW] 모든 boothId가 해당 eventId 소속인지 검증
        validateBoothOwnership(eventId, request);

        boothMapAreaRepository.deleteAllByEventMapId(eventMap.getId());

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

        // [NEW] 최종 저장이 끝났으므로 임시 snapshot은 제거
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
        // [NEW] snapshot 저장 전 행사 소유권 검증
        getAuthorizedEvent(eventAdminId, eventId);
        final EventMap eventMap = getEventMap(eventId, request.eventMapId());

        eventMap.updateMappingSnapshot(request.mappingSnapshot());
        log.info("[BoothMap] mapping snapshot updated {eventId: {}, eventMapId: {}}", eventId, eventMap.getId());
    }

    @Transactional(readOnly = true)
    public BoothMapResDto getBoothMap(final Long eventAdminId, final Long eventId) {
        // [NEW] 조회도 본인 행사만 가능하도록 소유권 검증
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
                // [MODIFIED] snapshot을 읽기 응답에 포함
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
        // [NEW] 업로드 전 행사 소유권 검증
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

        // [NEW] 새 이미지 업로드 시 과거 snapshot을 먼저 제거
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
                // [MODIFIED] 프론트 temp save 형식과 맞추기 위해 {areas:[...]} 구조로 저장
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

    // [NEW] 행사 조회 + 소유권 검증 공통화
    private Event getAuthorizedEvent(final Long eventAdminId, final Long eventId) {
        final Event event = eventRepository.findById(eventId)
                .orElseThrow(() -> new EventException(ErrorCode.EVENT_NOT_FOUND));

        validateEventOwnership(eventAdminId, event);
        return event;
    }

    // [NEW] eventMap이 실제로 요청한 eventId 소속인지 검증
    private EventMap getEventMap(final Long eventId, final Long eventMapId) {
        final EventMap eventMap = eventMapRepository.findById(eventMapId)
                .orElseThrow(() -> new EventException(ErrorCode.EVENT_MAP_NOT_FOUND));

        if (!eventMap.getEventId().equals(eventId)) {
            throw new BoothException(ErrorCode.BOOTH_EVENT_MISMATCH);
        }

        return eventMap;
    }

    // [NEW] 요청 사용자가 실제 주최자인지 검증
    private void validateEventOwnership(final Long eventAdminId, final Event event) {
        if (!event.getEventAdminId().equals(eventAdminId)) {
            throw new AuthException(ErrorCode.ACCESS_DENIED);
        }
    }

    // [NEW] 요청된 모든 boothId가 해당 행사 소속인지 검증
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

### 3-3. `BoothMapResDto.java`

```java
package com.freeline.domain.boothmap.dto.response;

import java.util.List;

import lombok.Builder;

import io.swagger.v3.oas.annotations.media.Schema;

@Builder
public record BoothMapResDto(

        @Schema(description = "행사 ID", example = "5")
        Long eventId,

        @Schema(description = "행사 지도 ID", example = "10")
        Long eventMapId,

        @Schema(description = "행사 지도 이미지 URL", example = "https://storage.example.com/map_v1.png")
        String mapImageUrl,

        // [NEW] 프론트가 draft 상태를 복원할 수 있도록 snapshot 필드 추가
        @Schema(description = "지도 임시 매핑 스냅샷 JSON", example = "{\"areas\":[]}")
        String mappingSnapshot,

        @Schema(description = "부스 영역 목록")
        List<BoothMapAreaResDto> booths
) {
}
```

### 3-4. `BoothMapAreaBulkUpsertReqDto.java`

```java
package com.freeline.domain.boothmap.dto.request;

import java.math.BigDecimal;
import java.util.List;

import jakarta.validation.Valid;
import jakarta.validation.constraints.DecimalMax;
import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.NotNull;

import lombok.Builder;

import io.swagger.v3.oas.annotations.media.Schema;

@Builder
public record BoothMapAreaBulkUpsertReqDto(
        @Schema(description = "행사 지도 ID", example = "10")
        @NotNull(message = "행사 지도 ID는 필수입니다.")
        Long eventMapId,

        @Valid
        @NotEmpty(message = "부스 영역 리스트는 비어 있을 수 없습니다.")
        List<AreaItem> areas
) {
    @Builder
    public record AreaItem(
            @Schema(description = "부스 ID", example = "101")
            @NotNull(message = "부스 ID는 필수입니다.")
            Long boothId,

            @Schema(description = "x 비율", example = "0.1050")
            @NotNull(message = "xRatio는 필수입니다.")
            // [NEW] 좌표 범위 0.0 ~ 1.0 검증
            @DecimalMin(value = "0.0", message = "xRatio는 0.0 이상이어야 합니다.")
            @DecimalMax(value = "1.0", message = "xRatio는 1.0 이하여야 합니다.")
            BigDecimal xRatio,

            @Schema(description = "y 비율", example = "0.2000")
            @NotNull(message = "yRatio는 필수입니다.")
            // [NEW] 좌표 범위 0.0 ~ 1.0 검증
            @DecimalMin(value = "0.0", message = "yRatio는 0.0 이상이어야 합니다.")
            @DecimalMax(value = "1.0", message = "yRatio는 1.0 이하여야 합니다.")
            BigDecimal yRatio,

            @Schema(description = "너비 비율", example = "0.1450")
            @NotNull(message = "widthRatio는 필수입니다.")
            // [NEW] 좌표 범위 0.0 ~ 1.0 검증
            @DecimalMin(value = "0.0", message = "widthRatio는 0.0 이상이어야 합니다.")
            @DecimalMax(value = "1.0", message = "widthRatio는 1.0 이하여야 합니다.")
            BigDecimal widthRatio,

            @Schema(description = "높이 비율", example = "0.1550")
            @NotNull(message = "heightRatio는 필수입니다.")
            // [NEW] 좌표 범위 0.0 ~ 1.0 검증
            @DecimalMin(value = "0.0", message = "heightRatio는 0.0 이상이어야 합니다.")
            @DecimalMax(value = "1.0", message = "heightRatio는 1.0 이하여야 합니다.")
            BigDecimal heightRatio
    ) {
    }
}
```

### 3-5. `BoothRepository.java`

```java
package com.freeline.domain.booth.repository;

import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import com.freeline.domain.booth.entity.Booth;

public interface BoothRepository extends JpaRepository<Booth, Long> {

    List<Booth> findAllByEventIdOrderByIdAsc(final Long eventId);

    // [NEW] 요청된 boothId 집합이 해당 eventId 소속인지 개수로 검증
    long countByIdInAndEventId(final List<Long> boothIds, final Long eventId);

    @Query("""
            SELECT b.id, b.name, ba.name, ba.company
            FROM Booth b
            LEFT JOIN BoothAdmin ba ON b.id = ba.boothId
            WHERE b.eventId = :eventId
            AND (:keyword IS NULL OR :keyword = ''
                 OR LOWER(b.name) LIKE LOWER(CONCAT('%', :keyword, '%'))
                 OR LOWER(ba.name) LIKE LOWER(CONCAT('%', :keyword, '%'))
                 OR LOWER(ba.company) LIKE LOWER(CONCAT('%', :keyword, '%')))
            ORDER BY b.name ASC
            """)
    List<Object[]> searchBoothsByKeyword(
            @Param("eventId") final Long eventId,
            @Param("keyword") final String keyword
    );
}
```

---

## 4. 프론트 연동 가이드

### 4-1. 정확한 수정 대상 파일 경로

`fe/freeline-super/src/app/events/[eventId]/page.tsx`

이 파일이 실제로 아래 두 역할을 동시에 담당하고 있었다.

- `GET /api/v1/boothmaps/events/{eventId}` 호출
- 지도 바운딩 박스 상태 `areas` 관리

따라서 `mappingSnapshot` 복원 로직을 넣어야 하는 정확한 파일은 위 경로가 맞다.

### 4-2. 핵심 적용 내용

1. `GET` 응답에서 `mappingSnapshot` 문자열을 읽는다.
2. `JSON.parse(mappingSnapshot)`로 복원한다.
3. 과거 데이터 호환을 위해
   - 배열 형태 `[...]`
   - 객체 형태 `{ areas: [...] }`
   둘 다 처리한다.
4. snapshot이 있으면 `areas` 상태를 snapshot 기반으로 복원한다.
5. snapshot이 없으면 기존처럼 `booths`를 기반으로 복원한다.

### 4-3. 적용한 핵심 스니펫

```tsx
import {
    boothMapApi,
    BoothAreaDraftResponse,
    BoothMapAreaResponse,
    BoothMapResponse,
    EditorAreaItem,
} from "@/lib/api/boothMap";

type SnapshotPayload = {
    areas?: Partial<EditorAreaItem>[];
} | Partial<EditorAreaItem>[];

const isRatioNumber = (value: unknown): value is number =>
    typeof value === "number" && Number.isFinite(value);

const normalizeAreaItem = (
    area: Partial<EditorAreaItem>,
    fallbackPrefix: string,
    index: number
): AreaItem | null => {
    if (
        !isRatioNumber(area.xRatio)
        || !isRatioNumber(area.yRatio)
        || !isRatioNumber(area.widthRatio)
        || !isRatioNumber(area.heightRatio)
    ) {
        return null;
    }

    return {
        localId: typeof area.localId === "string" && area.localId.length > 0
            ? area.localId
            : `${fallbackPrefix}-${index}-${Date.now()}`,
        boothId: typeof area.boothId === "number" ? area.boothId : null,
        boothName: typeof area.boothName === "string" ? area.boothName : undefined,
        xRatio: area.xRatio,
        yRatio: area.yRatio,
        widthRatio: area.widthRatio,
        heightRatio: area.heightRatio,
    };
};

const mapConfirmedAreas = (booths?: BoothMapAreaResponse[]): AreaItem[] => {
    if (!booths) {
        return [];
    }

    return booths.map((booth) => ({
        localId: `db-${booth.areaId || booth.boothId}`,
        boothId: booth.boothId,
        boothName: booth.boothName,
        xRatio: booth.xRatio,
        yRatio: booth.yRatio,
        widthRatio: booth.widthRatio,
        heightRatio: booth.heightRatio,
    }));
};

const parseSnapshotAreas = (mappingSnapshot?: string | null): AreaItem[] => {
    if (!mappingSnapshot) {
        return [];
    }

    try {
        const parsed = JSON.parse(mappingSnapshot) as SnapshotPayload;
        const rawAreas = Array.isArray(parsed) ? parsed : parsed.areas;

        if (!Array.isArray(rawAreas)) {
            return [];
        }

        return rawAreas
            .map((area, index) => normalizeAreaItem(area, "snapshot", index))
            .filter((area): area is AreaItem => area !== null);
    } catch (error) {
        console.error("Failed to parse mapping snapshot", error);
        return [];
    }
};

// GET /boothmaps/events/{eventId} 응답 복원
const mapRes = await boothMapApi.getBoothMap(eventId);
if (mapRes.data?.success && mapRes.data?.data) {
    const mapData = mapRes.data.data as BoothMapResponse;
    const snapshotAreas = parseSnapshotAreas(mapData.mappingSnapshot);
    const confirmedAreas = mapConfirmedAreas(mapData.booths);

    setLayoutImageUrl(mapData.mapImageUrl);
    setEventMapId(mapData.eventMapId);
    setAreas(snapshotAreas.length > 0 ? snapshotAreas : confirmedAreas);
    setHasUnsavedChanges(false);
}
```

### 4-4. 프론트 추가 보정 사항

- `fe/freeline-super/src/lib/api/boothMap.ts`에 `BoothMapResponse`, `BoothMapAreaResponse`, `BoothAreaDraftResponse` 타입을 추가했다.
- 업로드 응답의 AI draft도 같은 `AreaItem` 구조로 정규화하도록 변경했다.
- 백엔드가 최종 저장 후 snapshot을 지우므로, 저장 완료 후 새로고침하면 확정 영역(`booths`) 기준으로 정상 복원된다.

---

## 5. 테스트 및 검증 결과

### 5-1. 백엔드 단위 테스트

실행 명령:

```bash
cd be/Freeline
.\gradlew.bat test --tests "com.freeline.domain.boothmap.service.BoothMapServiceTest" --console=plain --rerun-tasks
```

결과:

- `BUILD SUCCESSFUL`

추가한 테스트 검증 내용:

- 벌크 저장 성공 시
  - 행사 소유권 검증 통과
  - boothId 소속 검증 통과
  - `mappingSnapshot` 초기화 확인
- 행사 소유자 불일치 시 `ACCESS_DENIED`
- 다른 행사 booth 포함 시 `BOOTH_EVENT_MISMATCH`
- 조회 응답에 `mappingSnapshot` 포함 확인
- 행사 없음 시 `EVENT_NOT_FOUND`

### 5-2. 백엔드 체크스타일

실행 명령:

```bash
cd be/Freeline
.\gradlew.bat checkstyleMain checkstyleTest --console=plain
```

결과:

- `BUILD SUCCESSFUL`

즉, Java import 순서와 체크스타일 규칙도 통과했다.

### 5-3. 프론트 프로덕션 빌드

실행 명령:

```bash
cd fe/freeline-super
npm run build
```

결과:

- `Compiled successfully`
- `Running TypeScript ...`
- `Generating static pages ...`
- 최종 빌드 성공

참고:

- Next.js가 lockfile 2개를 감지했다는 경고는 있었지만 빌드 실패는 아니었다.
- 현재 수정분과 직접 충돌하는 오류는 없었다.

---

## 6. 최종 변경 요약

이번 작업으로 `boothmap` 기능의 미완성 25% 중 실제 운영에 치명적이던 구간을 채웠다.

1. 백엔드 4개 API는 이제 `EVENT_ADMIN` 권한이 있어야만 호출된다.
2. 수정/업로드/조회 모두 요청 사용자가 해당 행사 주최자인지 검증한다.
3. 벌크 저장 시 boothId가 실제로 그 행사 소속인지 DB로 검증한다.
4. 좌표 비율은 DTO 레벨에서 `0.0 ~ 1.0` 범위 검증을 받는다.
5. 조회 API는 이제 `mappingSnapshot`을 함께 내려주므로 새로고침 시 draft 상태를 복원할 수 있다.
6. 프론트는 `mappingSnapshot`을 실제로 파싱해서 `areas` 상태를 복원한다.
7. 최종 저장 또는 새 지도 업로드 시 오래된 snapshot을 비워 stale draft가 남는 문제까지 함께 방지했다.

정리하면, 이번 반영으로 부스 지도 기능은 단순 Happy Path 수준에서 한 단계 올라가서, 권한/소유권/상태복원/정합성까지 포함한 프로덕션 대응 형태에 더 가까워졌다.
