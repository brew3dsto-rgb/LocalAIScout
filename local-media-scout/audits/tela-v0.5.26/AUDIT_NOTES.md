# Audit: sfumato-ai/tela v0.5.26 (2026-12-21)

Static diff audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo:** https://github.com/sfumato-ai/tela (tag `v0.5.26`, release published 2026-12-20 11:46 AM ET)
- **Diff range:** `v0.5.25..v0.5.26` (171 files changed, 18 commits)
- **Licence:** Business Source License 1.1 (BSL 1.1)
- **Repo age / author:** created 2025-11-29, 2,715 stars; frequent tagged releases by an established maintainer
- **Release binaries:** Continuous Integration (CI)-built Linux x86_64 (`cu134`, `cu128`) and Windows archives, plus separate `libtela_w4a4` libraries, with `SHA256SUMS.txt`

## Findings
- **Changes:** Lossless speed-ups (maintainer figures: RTX 4090 INT8 27.5 s to 21.0 s; RTX 3090 INT8 with Spark on 64.8 s to 53.1 s; RTX 5090 NVFP4 about 4% faster). Blackwell `sm_120a` Tensor Memory Accelerator (TMA) paths for NVFP4/NVFP4A8 matrix multiplies and dense FP8 attention; Spark sparse-attention tuning; fused INT8 kernels; unified `--latent-upscaler` refine options with `--stop-preview` and audio-state resume; fix for spectral Latent Consistency Model (LCM) ringing; RelayVSR long-video streaming with near-constant host RAM (about 112 GiB down to about 2.2 GiB peak); `tela serve` multi-shot and idle-unload options.
- **New network code:** `tela pull <recipe>` (opt-in only) downloads SHA-256- and size-pinned weight files listed in `native/presets/recipes.json` from `huggingface.co` (override with `HF_ENDPOINT`; HTTPS only; credentials in URLs refused). It runs only when the user calls `tela pull`; nothing is fetched at start-up.
- **Other checks:** `install.sh` / `install.ps1` unchanged. No obfuscated code, `eval`/`exec`, or bundled pickle weights.
- **Unchanged phones-home behaviour:** the Tiny AutoEncoder for H3 (TAEH3) preview decoder is auto-downloaded from `huggingface.co` if missing; explicit HTTPS model flags download only from `huggingface.co` or `civitai.com`.
- **Post-release `main`:** `fccaaa5` and `312ce9e` (2026-12-20/21) add a quantization-metadata fallback and `--prefix-noise-aug`; not part of v0.5.26 and not audited for release use. The only new `curl` lines in that range are in CI workflow files.

## Verdict: clean but phones home
Verify the archive against `SHA256SUMS.txt`, pre-place TAEH3 in `$TELA_MODELS/vae_approx/` (or pass `--preview linear`), skip `tela pull` and copy weights manually, and run offline with `TELA_OFFLINE=1 unshare -rn tela ...` or `firejail --net=none`.
