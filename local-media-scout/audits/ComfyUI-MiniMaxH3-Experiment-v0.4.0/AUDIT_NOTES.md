# Static Security Audit: Kentskooking/ComfyUI-MiniMaxH3-Experiment v0.4.0

- **Repo:** https://github.com/Kentskooking/ComfyUI-MiniMaxH3-Experiment
- **Reviewed tag / commit:** `v0.4.0` (`e5d518a`, 2026-12-21)
- **Repo age & author:** Repo created 2026-11-01 (21 stars); author account active since 2023-11-22 (8 public repos).
- **Licence:** MIT
- **Dependencies:** `numpy`, `scipy`, `Pillow>=10.1.0` (standard libraries; no `setup.py` or post-install hooks).
- **Static grep findings:**
  - Network calls: `conditioning/gemini_batch.py` (imported by `__init__.py`) implements an optional Gemini motion-description batching node that calls `https://generativelanguage.googleapis.com/v1beta/models` via `aiohttp` when explicitly executed with a user-supplied API key. No other runtime network calls were found in the sampling, masking, latent, or audio-envelope modules.
  - Obfuscation / `eval` / `exec` / pickle: None in runtime code (`base64` in `gemini_batch.py` encodes image payloads for the optional Gemini API; `subprocess` and `base64` hits elsewhere are strictly in `tests/`).
- **Verdict:** **clean but phones home** — Optional Gemini batching node contacts `generativelanguage.googleapis.com` if used. All local MiniMax-H3 audio-envelope, masked LoRA, and style-anchor nodes run locally without network access.
- **Note:** A static audit is not a guarantee. Do not place the Gemini node in workflows, and start ComfyUI offline with `unshare -rn` or `firejail --net=none`.
