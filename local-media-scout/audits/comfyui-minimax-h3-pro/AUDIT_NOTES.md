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

## Diff Audit: v0.9.0 -> v0.10.1 (2026-12-20)

- **url**: https://github.com/bardisty/comfyui-minimax-h3-pro/releases/tag/v0.10.1
- **verdict**: clean but phones home (unchanged from v0.9.0)
- **changes**: Adds bundled offline prompts (`minimax_h3_pro/example_prompt.py`) for all 12 example workflows (moved to `example_workflows/`), fixes run-report conflict with KJNodes `MiniMax H3 Prompt Weight`, and updates frontend settings/tests. Zero new network endpoints, zero `eval`/`exec`, zero pickle files. Optional Anthropic Claude API remains opt-in; local LLM and bundled-prompt modes are fully offline.


---

# Diff audit 2026-12-23: v0.12.0 (`ff115a1..v0.12.0`, HEAD `4d8a147`)

- Release: https://github.com/bardisty/comfyui-minimax-h3-pro/releases/tag/v0.12.0 (2026-12-22; plus v0.11.0 on 2026-12-21)
- Licence: GPL-3.0. CI-tested via GitHub Actions (`ci: release only what passes every test`).
- What's new: Hi-Res Size node (changing `hires_scale` no longer re-renders pass 1), Remake Chunked Sampler `window_seeds` per-window re-rolls + `--gpu-only` fix, Video to 24 fps node (without external FFmpeg), stricter local prompt writer (saves to disk, retries missing dialogue, stops early on incomplete output), clearer Fast Sampling fallback messages.
- Findings: new `urllib` / `api.comfy.org` and `subprocess` lines in the diff are confined to CI/release-verification scripts, not runtime ComfyUI nodes. Runtime network behavior is unchanged from v0.10.1: optional Anthropic API calls only when Claude is chosen as prompt writer (local LLM mode stays offline).

## Verdict: clean but phones home (optional Anthropic API only if selected; local LLM mode is offline). A static audit is not a guarantee.
