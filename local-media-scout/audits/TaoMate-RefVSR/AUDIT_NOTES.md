# Audit: TaoLiveAIGC/TaoMate-RefVSR (2026-12-18)

Static audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **GitHub repo:** https://github.com/TaoLiveAIGC/TaoMate-RefVSR (`main` CLI + `comfyui` branch, pushed 2026-12-17 6:41 AM ET)
- **Weights repo:** https://huggingface.co/TaoLiveAIGC/TaoMate-RefVSR (updated 2026-12-17 6:42 AM ET)
- **Licence:** MiniMax H3 Community License (weights) + Apache-2.0 / MIT third-party notices in `THIRD_PARTY_NOTICES.md`
- **Repo age / author:** created 2026-12-04, 61 stars, TaoLiveAIGC Team
- **Release binaries:** none (Python source + safetensors weights)

## Findings
- **Weights format:** `adapter.safetensors` (2.31 GB) and `upsampler.safetensors` (1.29 GB) — both `safetensors`, no pickle (`.pt`/`.ckpt`/`.bin`).
- **Network calls:** Core inference modules (`h3vsr/`, `digitalhuman_h3/`, `comfy_node.py`) contain no network calls or telemetry. `tools/prepare_weights.py` uses `huggingface_hub.hf_hub_download` against `https://huggingface.co` (`token=False`) when run explicitly to download weights.
- **Subprocess / install hooks:** `h3vsr/media.py` invokes `ffmpeg`/`ffprobe`; `comfy_node.py` spawns a local Python worker process. `pyproject.toml` uses standard `setuptools.build_meta` with pinned/bounded dependencies in `worker-requirements.txt` (`torch>=2.9,<3`, `transformers==4.57.6`, `diffusers==0.35.2`, `safetensors>=0.4.5`, etc.).
- **Obfuscation:** No `eval`/`exec`, base64 payloads, or hidden auto-downloads in the ComfyUI node.

## Verdict: clean but phones home
Phones home only if `tools/prepare_weights.py` is run (fetches weights from `huggingface.co`). Pre-place `adapter.safetensors` and `upsampler.safetensors` locally (usable directly in `tela` v0.5.24, `HyRo34/Minimax-H3-Temporal-Latent-Upscaler`, or this repo's worker) and run offline with `unshare -rn` or `firejail --net=none`.
