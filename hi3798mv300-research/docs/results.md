# Experimental results

## DRM v1.6.1

Historical GBM/EGL nonblocking scanout tests reported 600 events per cycle, zero missed, duplicate or bad events, mean interval 16666.66 microseconds and approximately 59.84–59.94 FPS. The recorded CMA free value after cleanup was 65280 KiB with a 64 MiB CMA pool. These results describe DRM-only tests, not complete multimedia playback.

## Video and deinterlacing

Experimental H.264 playback and zero-copy display were demonstrated. A temporal deinterlacing test reported 3452 pictures and 6903 outputs over approximately 139.8 seconds, with four fallback cases. A later picture-quality experiment showed live playback with occasional frame skips. These experiments do not establish production readiness.

## Remaining work

- HEVC and other hardware decoder paths are not established by these tests.
- Hardware encoding remains unverified.
- GPU playback triggered a kernel panic in an experimental Lima configuration; root cause and fix remain unconfirmed.
- Integrated audio/video synchronization and HDMI 50 Hz switching remain unfinished.
- USB warm reboot enumeration and storage I/O reliability require investigation.
- No production OTA or recovery system was validated.

Raw logs and source patches are not included in this preliminary documentation. Review their provenance and remove sensitive information before adding them.
