# gpu-unlock (Zagitta/gpu-unlock): static audit 2026-12-13, REJECTED for this scout

Static audit only: nothing was built or run. A static audit is not a guarantee.

- Repo: https://github.com/Zagitta/gpu-unlock (created 2026-10-18, last push 2026-12-02; about 23,900 stars; owner account is old (low numeric id). No root LICENSE file; README badge says GPL-2.0, and licenses/ holds GPL-2.0, NVIDIA-MIT and a CMP40HX-MIT notice). Linux only.
- What it is: a Linux kernel module (gpu_unlock) loaded at boot, before the NVIDIA driver, that removes the half-speed cap on FP16/BF16/TF32-with-FP32-accumulate tensor-core math on GeForce cards. Claims: RTX 30 series "stable" (RTX 3090 BF16 75 -> 125 TFLOPS, about +65%), RTX 40 and 20 "experimental", Blackwell (RTX 50) not supported. No change for INT8/FP8/INT4 or memory-bound decoding.
- Install: needs root (dkms/make install-*, grub kernel parameter gpu_unlock.targets=all, initramfs rebuild). firmware/fetch_artifacts.py downloads NVIDIA's driver archive from download.nvidia.com to extract GSP firmware used by the unlock; packaging/unraid scripts curl releases.unraid.net and cdn.kernel.org.

## Why rejected
- It is ring-0 code that runs as root, takes over the GPU before the vendor driver and uses firmware extracted from a downloaded driver. This scout cannot give meaningful assurance on kernel/firmware code from a static grep, and the install cannot be done without sudo (outside this scout's rules). Python helper scripts have no obfuscation; the only subprocess is a zstd call. Verdict is about risk class, not evidence of malice.

## Verdict: rejected (kernel module needing root, firmware extraction; not auditable to the standard used here). A static audit is not a guarantee.
