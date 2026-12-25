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


---

# Diff audit 2026-12-23: v3.0 (`84f4245..6776c5b`)

- Commit: `6776c5b` (2026-12-22, `feat(v3.0): V3 temporal upscaler support, Ultra V2 workflow & updated demos`)
- Weights: https://huggingface.co/BobMcoy/MinimaxH3_Temporal_Upscaler4x (`minimax_h3_temporal_upscaler_4x_desmear_v3_bf16.safetensors`, 661 MB; experimental `v3b_rf_exp_bf16.safetensors`, 704 MB — all `.safetensors`)
- Licence: No `LICENSE` file in repo (unchanged from prior audits).
- Code diff (`84f4245..6776c5b`): touches only `__init__.py`, `temporal_checkpoint.py`, `pyproject.toml`, workflow JSONs (`05_MiniMax_H3_Ultra_V2.json`), and documentation/demos.
- Findings: zero network calls, zero install hooks, zero `eval`/`exec`/`subprocess`/`base64`, `.safetensors` weights only.

## Verdict: clean. A static audit is not a guarantee.

## Incremental Diff Audit (2026-12-25, commit `2076564`, Ultra V2.1)
- **Diff range:** `6776c5b..2076564` (4 files: `__init__.py`, `workflows/06_MiniMax_H3_Ultra_V2.1.json`, `README.md`, `WORKFLOW_LEDGER.md`).
- **Changes:** Adds Pi-H3 1.5 Ultra V2.1 workflow, `turbo_5step`/`6step`/`8step` and `piflow_4step`/`5step` schedules, and extends Auto-OOM Guard to unload text encoders / auxiliary models before Pass-1 on `<= 16.5 GB` VRAM GPUs.
- **Security check:** Zero new imports, zero network calls, zero install hooks, `.safetensors` only.
- **Verdict:** **clean**
