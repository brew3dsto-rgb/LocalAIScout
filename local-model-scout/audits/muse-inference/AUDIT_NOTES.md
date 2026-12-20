# Static Security Audit: meta-models/muse-inference

- **Repository:** https://github.com/meta-models/muse-inference
- **Reviewed tag / commit:** `v0.1.0rc7` (`2324b70`, 2026-12-19)
- **Licence:** Apache-2.0
- **Audit date:** 2026-12-20 (America/New_York)
- **Verdict:** `clean`

> Note: A static audit inspects source files only (no code or install scripts were executed) and is not a security guarantee.

## Findings

1. **Install hooks (`pyproject.toml`, `install.py`, `setup.py`):**
   - `install.py` is a 25-line wrapper around `pip install .` (or `-e .`).
   - `pyproject.toml` uses a local `build_backend/_build_backend.py` and pins `torch==2.15.0`, `transformers>=5.18,<5.19`, `fastapi`, `uvicorn`, `huggingface-hub`, `httpx`.
2. **Network calls & telemetry:**
   - `download.py` fetches model snapshots from Hugging Face (`meta-models/Muse-Glimmer-1.5-30B-ExecuTorch`) via `huggingface-hub` / `httpx` and verifies each file against the snapshot's SHA-256 checksum.
   - `webui.py` and `launch.py` bind to `127.0.0.1` / configured local host with `trust_env=False`.
   - No analytics, Sentry, PostHog, Mixpanel, or background telemetry endpoints found in `python/src/muse_inference/`.
3. **Obfuscation, pickle weights & prebuilt binaries:**
   - No `eval()`, `exec()`, or base64-obfuscated payloads found in runtime Python sources.
   - No `.pt`/`.pkl`/`.pth` pickle weights or unexpected prebuilt binaries committed to the source repo (model downloads use ExecuTorch `.pte` / `.ptd` / `.ptn` artifacts verified by SHA-256).
   - Release wheels on PyPI/GitHub include compiled native CUDA/ROCm/Metal workers built via `packaging/`.
4. **Hardware gating (`models.yaml`):**
   - `cuda-nvfp4-text` and `cuda-nvfp4-text-vision` require `min_sm: 120, max_sm: 120` (Blackwell only, no PTX fallback).
   - `cuda-int4-text` and `cuda-int4-text-vision` require `min_sm: 80` (Ampere / Ada / Blackwell).
