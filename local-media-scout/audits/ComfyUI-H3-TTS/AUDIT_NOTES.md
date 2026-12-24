# Static audit 2026-12-24: ComfyUI-H3-TTS v0.1.0

- Repo: https://github.com/javawock7618/ComfyUI-H3-TTS (commit `568a8ba`, v0.1.0, created and pushed 2026-12-24; author account created 2025-03-01, 8 public repos)
- Licence: MIT (`LICENSE`)
- Method: Static clone and grep scan of `__init__.py`, `nodes.py`, `pyproject.toml`, `web/`, and `workflows/`. Nothing was installed or executed.

## Findings
- `pyproject.toml` declares `dependencies = []` (no external packages installed; relies only on standard ComfyUI, PyTorch, NumPy, Pillow, optional OpenCV/PyAV).
- Zero network calls (`requests`, `urllib`, `httpx`, `aiohttp`, `socket`, `subprocess`, `hf_hub_download`, or hardcoded remote URLs).
- Zero install-time scripts (`setup.py`, `install.py`), zero `eval`/`exec`/base64 obfuscation, and zero bundled pickle weight files.
- Source-only ComfyUI custom node pack (no release binaries).

## Verdict: clean. A static audit is not a guarantee.
