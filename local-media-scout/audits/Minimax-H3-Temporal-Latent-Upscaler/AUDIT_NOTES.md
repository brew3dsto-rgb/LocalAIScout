# Audit: HyRo34/Minimax-H3-Temporal-Latent-Upscaler (2026-12-18 update)

Static diff audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo:** https://github.com/HyRo34/Minimax-H3-Temporal-Latent-Upscaler (HEAD `115f43b`, 2026-12-17 3:56 PM ET)
- **Diff range:** `240ba87..115f43b` (15 commits)
- **Licence:** `LICENSES/LBH-MIT.txt` (MIT notice for adapted LBH upscaler; no separate top-level LICENSE file for wrapper)
- **Repo age / author:** created 2026-11-21, 50 stars
- **Release binaries:** none (pure Python ComfyUI node pack)

## Findings
- **Changes:** Adds native Pass-3 OpenRegenerate-IC + temporal upscale workflow (`04_MiniMax_H3_Temporal_OpenRegenerate_IC.json`), native TaoMate-RefVSR spatial upsampler loader up to `4.0x` `spatial_scale` with area-aware tiling and `taomate_2step` schedule, Pass-1 dense quality guard, Pass-3 HD I2V/FL2V/Ref2V re-encoding, 1st-order forecasting cache, BF16 per-pass Bypass LoRA, and 8 GB–16 GB VRAM out-of-memory guards.
- **Network / install / code safety:** Zero network calls, zero auto-downloads, zero `subprocess`/`os.system`, zero `eval`/`exec`/base64, zero pickle loads. Single dependency in `requirements.txt` and `pyproject.toml`: `safetensors`.

## Verdict: clean
Pre-place the `safetensors` upscaler/LoRA weights locally and start ComfyUI offline with `unshare -rn` or `firejail --net=none`.
