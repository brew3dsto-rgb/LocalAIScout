# Audit: HyRo34/Minimax-H3-Temporal-Latent-Upscaler v2.1.0 (2026-12-21)

Static diff audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo:** https://github.com/HyRo34/Minimax-H3-Temporal-Latent-Upscaler (HEAD `84f4245`, 2026-12-20 3:43 PM ET)
- **Diff range:** `115f43b..84f4245` (5 commits; `pyproject.toml` version 2.0.0 to 2.1.0)
- **Licence:** `LICENSES/LBH-MIT.txt` (MIT notice for the adapted LBH upscaler; no separate top-level licence for the wrapper)
- **Repo age / author:** created 2026-11-21, 65 stars
- **Release binaries:** none (pure Python ComfyUI node pack; a Hugging Face sync workflow publishes the mirror)

## Findings
- **Changes:** v2.1.0 merges the experimental branch: new workflow `05_MiniMax_H3_Experimental.json` (5-step FlashGen draft at 480p, 2-step adaptive 4x temporal de-smear, TaoMate-RefVSR 1.6x / 2.24x spatial upscale to 1376x768 or 1920x1088), faster 1088p out-of-memory guard, workflow cleanup for ComfyUI v0.48, optional `MiniMaxH3LayoutGuidance` and `MiniMaxH3RefPrune` nodes, and workflow 05 now points at the public CCP6/DopeRef INT8 checkpoint.
- **Network / install / code safety:** the diff of Python files and `pyproject.toml` adds no URLs, network libraries, downloads, `subprocess`, `eval`/`exec`, base64 or pickle loads. Whole-repo scan: no network calls, no hardcoded URLs in code, no binaries. Only dependency: `safetensors`. The single `eval()` hit is `model.eval()` (inference mode).

## Verdict: clean
Pre-place the `.safetensors` upscaler, LoRA and checkpoint files locally and start ComfyUI offline with `unshare -rn` or `firejail --net=none`.
