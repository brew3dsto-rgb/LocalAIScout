# Audit: sfumato-ai/tela v0.5.24 (2026-12-18)

Static diff audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo / Release:** https://github.com/sfumato-ai/tela/releases/tag/v0.5.24 (commit `5fd228e`, released 2026-12-17 1:23 PM ET)
- **Diff range:** `v0.5.23..v0.5.24` (14 commits)
- **Licence:** Business Source License 1.1 (BSL 1.1; free for personal/non-commercial use and entities under USD 1M finances; converts to Apache-2.0 after 4 years)
- **Repo age / author:** created 2026-11-29, 2,390 stars, established maintainer and contributors
- **Release binaries:** CI-built (automated GitHub Actions build) by `github-actions[bot]` with `SHA256SUMS.txt` for `cu134` and `cu128` Linux/Windows builds

## Findings
- **New features:** LiteCa step cache (`--step-cache liteca`, PR #453), native TaoMate-RefVSR 2K video upscaler (PR #426/#452), `--spectral speed` coarse-step reference shrinking (PR #454), optional NVENC (`h264_nvenc`) MP4 output and pipeline speedups (PR #451), latent-upscaler stage-2 canvas pin fix (PR #446), and Ideogram 4.6 dev masked inpainting/img2img (PR #448).
- **Network / subprocess:** Diff adds no new network clients or external hosts in engine code. New `os::run_subprocess_stdin` call in video output only pipes raw RGB frames to local `ffmpeg` (with optional `h264_nvenc`).
- **Unchanged phones-home behaviour:** TAEH3 preview decoder auto-downloads from `huggingface.co` if missing; model flags given an HTTPS URL download only from `huggingface.co` or `civitai.com`.
- **Obfuscation / install hooks / weights:** No obfuscated code, `eval`/`exec`, or bundled pickle weights.

## Verdict: clean but phones home
Verify the release tarball against `SHA256SUMS.txt`, pre-place TAEH3 in `$TELA_MODELS/vae_approx/` (or pass `--preview linear`), and run offline with `TELA_OFFLINE=1 unshare -rn tela ...` or `firejail --net=none`.
