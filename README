# Hi3798MV300 Linux research

Unofficial experimental research on a HiSilicon Hi3798MV300 set-top box. The objective was to investigate Linux hardware enablement and multimedia interoperability. This is a documentation-only preliminary release, not a ready-to-flash firmware or a claim of upstream support.

## Experimental results

| Subsystem | Observed result |
|---|---|
| Boot | ARM64 experimental Linux boot via TFTP, without writing eMMC |
| DRM/KMS | 1920x1080 experimental scanout; 600 page-flip events per test cycle, no missed or duplicate events, approximately 16.667 ms mean interval |
| DMA-BUF | EGL import and experimental zero-copy video display |
| CMA | Stable free memory after repeated DRM-only test cycles |
| Video | Experimental H.264 hardware decoding and live IPTV playback |
| VPSS | Experimental temporal deinterlacing, approximately 49.37 output fields/s in one recorded test |
| Audio | HDMI PCM test successful; integrated playback synchronization unfinished |
| Input | IR remote working |
| Storage | USB hotplug tested; warm reboot enumeration and I/O issues remain |
| CPU | Four cores, 1.2 GHz performance governor tested |

These are historical development observations summarized from project notes, not independently reproduced benchmarks. Results apply to the tested board and software revisions only.

## Documentation

- [Test history and limitations](docs/results.md)
- [Android baseline](docs/android.md)
- [Publication checklist](docs/publication.md)

## Scope and safety

No proprietary SDK, firmware, binary libraries, disassembly, private keys, device dumps or kernel patches are included. Do not flash an unverified image. This project is unofficial and not affiliated with HiSilicon. No warranty is provided. Source code and documentation licensing must be confirmed by the rights holder before public release.
