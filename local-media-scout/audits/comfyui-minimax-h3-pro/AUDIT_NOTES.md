# Audit: bardisty/comfyui-minimax-h3-pro v0.9.0 (2026-12-18 update)

Static diff audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo / Release:** https://github.com/bardisty/comfyui-minimax-h3-pro/releases/tag/v0.9.0 (commit `5653b6e`, released 2026-12-17 9:30 PM ET)
- **Diff range:** `v0.8.3..v0.9.0`
- **Licence:** GPL-3.0
- **Repo age / author:** created 2026-12-08, 3 stars, active maintainer
- **Release binaries:** none (Python ComfyUI node pack + bundled example media)

## Findings
- **Changes:** Clean local vision LLM provider option (e.g. Qwen3-VL 8B FP8) for Context-IR Prompt, H3-Image Prompt, and Remake Prompt; new `enabled` stop switches; bundled sample media copied locally into `ComfyUI/input/`; live progress status; updated hi-res pass presets.
- **Network / install / code safety:** Zero new network calls, `eval`/`exec`, or obfuscation in runtime code (`urllib` additions exist only in `.github/scripts/check_examples.py` and `.github/comfyui-compat/` CI checks).
- **Unchanged phones-home behaviour:** Optional Anthropic API call only if the user selects Claude as prompt provider; selecting `local LLM (llm input)` keeps execution local.

## Verdict: clean but phones home
Select `local LLM (llm input)` (never Claude) and start ComfyUI offline with `unshare -rn` or `firejail --net=none`.
