# FrameAttention: static audit 2026-12-15

- Repo: https://github.com/JusenD/FrameAttention (created 2026-10-29, code pushed 2026-12-14, 2 commits, version 0.2.3). Paper arXiv 2612.16349.
- Licence: none. No LICENSE file and no licence field, so all rights are reserved by default.
- Author: account created 2022, 11 public repos.
- What it is: frame-aware sparse attention kernels (PyTorch + Triton, BF16) for video diffusion. Claims 1.74x end-to-end on Wan2.1-1.3B (81 frames, 480p) and shows MiniMax-H3 samples.
- Findings: no network code, no URLs, no install hooks beyond a plain setuptools build, deps torch and triton only (unpinned), no eval/exec, no binaries or weights.
- Why not reported: it is an operator only. It needs per-layer calibrated spatial templates that are not published, and there is no Wan, H3 or ComfyUI integration yet. No licence.

## Verdict: clean (code), skipped for now (no licence, no model integration or calibration files). A static audit is not a guarantee.
