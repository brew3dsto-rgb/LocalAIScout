# Audit: sfumato-ai/tela v0.5.25 (2026-12-19)

Static diff audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo:** https://github.com/sfumato-ai/tela (tag `v0.5.25`, commit `864dd15`, published 2026-12-18 12:04 PM ET)
- **Diff range:** `v0.5.24..v0.5.25` (60 files changed, 4 commits: PRs #458, #461, #462, #463)
- **Licence:** Business Source License 1.1 (BSL 1.1)
- **Repo age / author:** Active maintainer (`sfumato-ai`, ScrapeGraphAI Inc.), frequent tagged releases
- **Release binaries:** Continuous Integration (CI)-built via `.github/workflows/release.yml` for Linux x86_64 (`cu134` and `cu128`) and Windows, accompanied by `SHA256SUMS.txt`

## Findings
- **Changes:**
  - PR #458: Fixes Spark + Spectral chunked audio buzzing and chunked attention statistics bugs in `native/src/kernels/attn/chunked.cu`.
  - PR #461: Adds static, runtime, Nsight Systems (`nsys`), and Central Processing Unit (CPU) fast-path contract guards plus 8 hot-path fixes; exposes local CUDA graph / fast-path diagnostics on the local `/health` endpoint in `native/apps/tela/serve/routes.cpp`.
  - PR #462: Adds read-only local HuggingFace Hub cache resolution (`$HF_HUB_CACHE` / `$HF_HOME/hub` / `~/.cache/huggingface/hub`) as a disk fallback after `$TELA_MODELS` and `$COMFYUI_MODELS` (disable with `HF_HUB_CACHE=off`).
- **Network / install / code safety:** No new network endpoints introduced in `v0.5.24..v0.5.25`; HuggingFace Hub cache lookup is strictly local read-only disk resolution. No obfuscated code, `eval`/`exec`, install-time hooks, or bundled pickle weights.
- **Unchanged phones-home behaviour:** TAEH3 preview decoder auto-downloads from `huggingface.co` if missing; explicit HTTPS model flags download only from `huggingface.co` or `civitai.com`.

## Verdict: clean but phones home
Verify the release archive against `SHA256SUMS.txt`, pre-place TAEH3 in `$TELA_MODELS/vae_approx/` (or pass `--preview linear`), and run offline with `TELA_OFFLINE=1 unshare -rn tela ...` or `firejail --net=none`.
