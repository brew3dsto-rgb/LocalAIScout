# Audit: ShaoDingBao/ComfyUI-MoBack v1.0.1 (2026-12-18)

Static audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo:** https://github.com/ShaoDingBao/ComfyUI-MoBack (v1.0.1, updated 2026-12-18 2:55 AM ET)
- **Licence:** Apache-2.0
- **Repo age / author:** created 2026-12-10, 88 stars, Orange-3DV-Team researchers
- **Release binaries:** none (Python ComfyUI node pack + `MoBack-Turbo-FP8.sha256` checksums)

## Findings
- **Purpose:** 4-step, maskless video background replacement and subject relighting in ComfyUI (`MoBack-Turbo`), supporting text prompts, reference backgrounds, or edited keyframe propagation.
- **Network / auto-downloads:** Zero network imports or auto-download calls in runtime Python code; user places weights locally and can verify FP8 checkpoints against the bundled `MoBack-Turbo-FP8.sha256`.
- **Weights / pickle safety:** Experts load from `.safetensors`; `moback_core/models/vae.py` uses `torch.load(..., map_location="cpu", weights_only=True)`.
- **Dependencies:** Standard packages (`transformers>=4.57.0`, `diffusers>=0.35.0,<0.40`, `peft>=0.15.0`, `accelerate>=1.0.0`, `safetensors>=0.5.0`, `av`, `imageio`, `imageio-ffmpeg`, `einops`). No `setup.py`, postinstall hooks, `eval`/`exec`, or obfuscation.

## Verdict: clean
Verify FP8 checkpoints against `MoBack-Turbo-FP8.sha256` after downloading, then start ComfyUI offline with `unshare -rn` or `firejail --net=none`.
