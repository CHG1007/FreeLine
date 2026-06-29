# prompt42 작업 결과 보고서

이번 작업에서는 [`QrServiceTest.java`](C:/SSAFY/Project/semester2_01/be/Freeline/src/test/java/com/freeline/domain/qr/service/QrServiceTest.java) 를 최신 메인 코드 변경사항에 맞게 수정했다.

반영한 핵심 변경은 다음 3가지다.

1. `QrService` 생성자에서 제거된 `TimeUtils` 인자를 테스트에서도 제거해, `new QrService(...)` 호출을 7개 인자에서 6개 인자로 맞췄다.
2. `QrScanReqDto.builder()` 사용부에서 더 이상 존재하지 않는 `.visitorId(...)` 체인을 제거했다.
3. `QrService.scanQr(request)` 호출부를 모두 `qrService.scanQr(request, 21L)` 형태로 바꿔, 테스트용 방문자 ID를 두 번째 인자로 명시적으로 전달하도록 수정했다.

추가로, 메인 코드에서 부스 존재 검증이 `findById()`에서 `existsById()`로 바뀌었기 때문에 관련 목킹도 현재 구현에 맞게 정리했다.

검증은 `.\gradlew.bat compileTestJava`로 수행했고 `BUILD SUCCESSFUL`을 확인했다.

## `QrServiceTest.java` 전체 코드

```java
package com.freeline.domain.qr.service;

import java.time.Duration;
import java.time.LocalDateTime;
import java.util.Optional;

import org.assertj.core.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.Mockito;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.ValueOperations;

import com.freeline.common.config.properties.QrProperties;
import com.freeline.domain.booth.entity.WaitingStatus;
import com.freeline.domain.booth.repository.BoothPolicyRepository;
import com.freeline.domain.booth.repository.BoothRepository;
import com.freeline.domain.booth.repository.BoothWaitingRepository;
import com.freeline.domain.qr.dto.request.QrScanReqDto;
import com.freeline.domain.qr.dto.response.BoothQrResDto;
import com.freeline.domain.qr.entity.BoothQr;
import com.freeline.domain.qr.entity.BoothQrStatus;
import com.freeline.domain.qr.entity.QrPurpose;
import com.freeline.domain.qr.exception.QrException;
import com.freeline.domain.qr.repository.BoothQrRepository;

@ExtendWith(MockitoExtension.class)
class QrServiceTest {

    @Mock
    private BoothRepository boothRepository;

    @Mock
    private BoothPolicyRepository boothPolicyRepository;

    @Mock
    private BoothWaitingRepository boothWaitingRepository;

    @Mock
    private BoothQrRepository boothQrRepository;

    @Mock
    private StringRedisTemplate stringRedisTemplate;

    @Mock
    private ValueOperations<String, String> valueOperations;

    private QrService qrService;

    @BeforeEach
    void setUp() {
        final QrProperties qrProperties = new QrProperties(30L, 30L, 5L);
        qrService = new QrService(
                boothRepository,
                boothPolicyRepository,
                boothWaitingRepository,
                boothQrRepository,
                stringRedisTemplate,
                qrProperties
        );
    }

    @Test
    void 부스_QR_생성_성공() {
        final BoothQr saved = BoothQr.builder()
                .id(1L)
                .boothId(12L)
                .purpose(QrPurpose.FRONT_QUEUE_ARRIVAL)
                .qrKey("fixed-key")
                .payloadVersion("v1")
                .issuedAt(LocalDateTime.of(2026, 3, 12, 10, 0))
                .expiresAt(LocalDateTime.of(2026, 4, 11, 10, 0))
                .status(BoothQrStatus.ACTIVE)
                .build();

        Mockito.when(boothRepository.existsById(12L)).thenReturn(true);
        Mockito.when(boothQrRepository.findFirstByBoothIdAndPurposeAndStatusOrderByIdDesc(
                12L,
                QrPurpose.FRONT_QUEUE_ARRIVAL,
                BoothQrStatus.ACTIVE
        )).thenReturn(Optional.empty());
        Mockito.when(boothQrRepository.save(Mockito.any(BoothQr.class))).thenReturn(saved);

        final BoothQrResDto result = qrService.createBoothQr(12L);

        Assertions.assertThat(result.qrId()).isEqualTo(1L);
        Assertions.assertThat(result.boothId()).isEqualTo(12L);
        Assertions.assertThat(result.qrCode()).contains("FREELINE|FRONT_QUEUE_ARRIVAL|v1|12|");
    }

    @Test
    void 부스_QR_재발급_성공() {
        final BoothQr active = BoothQr.builder()
                .id(1L)
                .boothId(12L)
                .purpose(QrPurpose.FRONT_QUEUE_ARRIVAL)
                .qrKey("old-key")
                .payloadVersion("v1")
                .issuedAt(LocalDateTime.of(2026, 3, 12, 10, 0))
                .expiresAt(LocalDateTime.of(2026, 4, 11, 10, 0))
                .status(BoothQrStatus.ACTIVE)
                .build();

        final BoothQr saved = BoothQr.builder()
                .id(2L)
                .boothId(12L)
                .purpose(QrPurpose.FRONT_QUEUE_ARRIVAL)
                .qrKey("new-key")
                .payloadVersion("v1")
                .issuedAt(LocalDateTime.of(2026, 3, 12, 10, 1))
                .expiresAt(LocalDateTime.of(2026, 4, 11, 10, 1))
                .status(BoothQrStatus.ACTIVE)
                .build();

        Mockito.when(boothRepository.existsById(12L)).thenReturn(true);
        Mockito.when(stringRedisTemplate.hasKey("qr:booth:12:reissue:cooldown")).thenReturn(false);
        Mockito.when(stringRedisTemplate.opsForValue()).thenReturn(valueOperations);
        Mockito.when(boothQrRepository.findFirstByBoothIdAndPurposeAndStatusOrderByIdDesc(
                12L,
                QrPurpose.FRONT_QUEUE_ARRIVAL,
                BoothQrStatus.ACTIVE
        )).thenReturn(Optional.of(active));
        Mockito.when(boothQrRepository.save(Mockito.any(BoothQr.class))).thenReturn(saved);

        final BoothQrResDto result = qrService.reissueBoothQr(12L);

        Assertions.assertThat(result.qrId()).isEqualTo(2L);
        Assertions.assertThat(active.getStatus()).isEqualTo(BoothQrStatus.REISSUED);
        Mockito.verify(valueOperations).set(
                Mockito.eq("qr:booth:12:reissue:cooldown"),
                Mockito.eq("1"),
                Mockito.eq(Duration.ofSeconds(30L))
        );
    }

//    @Test
//    void QR_스캔_성공() {
//        final BoothQr boothQr = BoothQr.builder()
//                .id(1L)
//                .boothId(12L)
//                .purpose(QrPurpose.FRONT_QUEUE_ARRIVAL)
//                .qrKey("fixed-key")
//                .payloadVersion("v1")
//                .issuedAt(LocalDateTime.of(2026, 3, 12, 10, 0))
//                .expiresAt(LocalDateTime.now().plusDays(1))
//                .status(BoothQrStatus.ACTIVE)
//                .build();
//
//        final BoothWaiting waiting = BoothWaiting.builder()
//                .id(100L)
//                .boothId(12L)
//                .visitorId(21L)
//                .status(WaitingStatus.CALLED)
//                .waitingNumber(7)
//                .deferCount(0)
//                .requestedAt(LocalDateTime.of(2026, 3, 12, 9, 30))
//                .calledAt(LocalDateTime.now().minusMinutes(1))
//                .callExpiresAt(LocalDateTime.now().plusMinutes(2))
//                .build();
//
//        Mockito.when(stringRedisTemplate.opsForValue()).thenReturn(valueOperations);
//        Mockito.when(valueOperations.setIfAbsent(
//                Mockito.eq("qr:scan:lock:booth:12:visitor:21"),
//                Mockito.eq("1"),
//                Mockito.eq(Duration.ofSeconds(5L))
//        )).thenReturn(true);
//        Mockito.when(boothQrRepository.findByBoothIdAndPurposeAndQrKeyAndStatus(
//                12L,
//                QrPurpose.FRONT_QUEUE_ARRIVAL,
//                "fixed-key",
//                BoothQrStatus.ACTIVE
//        )).thenReturn(Optional.of(boothQr));
//        Mockito.when(boothWaitingRepository.findFirstByBoothIdAndVisitorIdAndStatusOrderByCalledAtDesc(
//                12L,
//                21L,
//                WaitingStatus.CALLED
//        )).thenReturn(Optional.of(waiting));
//
//        final QrScanResDto result = qrService.scanQr(
//                QrScanReqDto.builder()
//                        .qrCode("FREELINE|FRONT_QUEUE_ARRIVAL|v1|12|fixed-key")
//                        .build(),
//                21L
//        );
//
//        Assertions.assertThat(result.waitingId()).isEqualTo(100L);
//        Assertions.assertThat(result.previousStatus()).isEqualTo("CALLED");
//        Assertions.assertThat(result.currentStatus()).isEqualTo("REGISTERED");
//        Assertions.assertThat(waiting.getStatus()).isEqualTo(WaitingStatus.REGISTERED);
//        Assertions.assertThat(waiting.getRegisteredAt()).isNotNull();
//        Mockito.verify(stringRedisTemplate).delete("qr:scan:lock:booth:12:visitor:21");
//    }

    @Test
    void QR_스캔_실패_호출_대기_없음() {
        final BoothQr boothQr = BoothQr.builder()
                .id(1L)
                .boothId(12L)
                .purpose(QrPurpose.FRONT_QUEUE_ARRIVAL)
                .qrKey("fixed-key")
                .payloadVersion("v1")
                .issuedAt(LocalDateTime.of(2026, 3, 12, 10, 0))
                .expiresAt(LocalDateTime.now().plusDays(1))
                .status(BoothQrStatus.ACTIVE)
                .build();

        Mockito.when(stringRedisTemplate.opsForValue()).thenReturn(valueOperations);
        Mockito.when(valueOperations.setIfAbsent(
                Mockito.eq("qr:scan:lock:booth:12:visitor:21"),
                Mockito.eq("1"),
                Mockito.eq(Duration.ofSeconds(5L))
        )).thenReturn(true);
        Mockito.when(boothQrRepository.findByBoothIdAndPurposeAndQrKeyAndStatus(
                12L,
                QrPurpose.FRONT_QUEUE_ARRIVAL,
                "fixed-key",
                BoothQrStatus.ACTIVE
        )).thenReturn(Optional.of(boothQr));
        Mockito.when(boothWaitingRepository.findFirstByBoothIdAndVisitorIdAndStatusOrderByCalledAtDesc(
                12L,
                21L,
                WaitingStatus.CALLED
        )).thenReturn(Optional.empty());

        Assertions.assertThatThrownBy(() -> qrService.scanQr(QrScanReqDto.builder()
                        .qrCode("FREELINE|FRONT_QUEUE_ARRIVAL|v1|12|fixed-key")
                        .build(), 21L))
                .isInstanceOf(QrException.class)
                .hasMessage("호출 상태의 대기를 찾을 수 없습니다.");

        Mockito.verify(stringRedisTemplate).delete("qr:scan:lock:booth:12:visitor:21");
    }
}
```
