# Original Android baseline

The tested receiver reported Android 9 (API 28), ARM32 userspace and kernel 4.9.118, Treble enabled, VNDK 28, system-as-root enabled and no physical A/B update layout. Some marketing-facing Android properties were inconsistent with the underlying platform. The device has approximately 1 GiB RAM and nominal 8 GB eMMC.

A generic AOSP image is a candidate for further testing, not a confirmed working port. Binder protocol compatibility must be verified before selecting an image. Original vendor HAL compatibility, hardware video decoding, audio, display, network and recovery all require validation. Raw eMMC was visible in the experimental Linux environment, but named partitions were not exposed and initial signature checks did not confirm the proposed offsets. Do not use guessed offsets for writes.
