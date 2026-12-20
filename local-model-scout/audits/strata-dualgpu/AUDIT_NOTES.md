# Static Security Audit: cobra91/Strata-DualGPU (feat/muse-glimmer-gguf)

- **Repository:** https://github.com/cobra91/Strata-DualGPU/tree/feat/muse-glimmer-gguf
- **Reviewed commit:** `df9ce31` (2026-12-20)
- **Licence:** MIT
- **Audit date:** 2026-12-20 (America/New_York)
- **Verdict:** `clean but phones home`

> Note: A static audit inspects source files only (no code or install scripts were executed) and is not a security guarantee.

## Findings

1. **Install & update hooks (`START-HERE.bat`, `UPDATE.bat`):**
   - Windows-first launcher scripts (`START-HERE.bat`, `UPDATE.bat`) invoke `git pull` and download/update engine packages and a bundled Python runtime when run with setup/update flags. Because these scripts contact remote endpoints during setup/update, the repo is classified as `clean but phones home` rather than strictly offline-clean.
2. **Network calls & telemetry:**
   - Local server/bridge scripts (`terminal/integrations/harness/`) communicate over `http://127.0.0.1`.
   - References to `telemetry` in `terminal/strata_cli/dashboard.py` pertain to local inference performance metrics from the local server, not external analytics.
3. **Obfuscation, pickle weights & binary files:**
   - No `eval()`, `exec()`, or obfuscated shell payloads found in scanned Python/C++/Rust sources.
   - No `.pt`/`.pkl` pickle weights found.
   - Contains multiple `.bin` data fixtures under `terminal/data/` and `terminal/tests/data/` (draft vocabularies, expert profiles, quant test vectors).
4. **Recommendation status:**
   - Experimental Windows-first feature branch targeting `Muse-Glimmer-1.5-30B-UD-IQ3_XXS` + DFlash-2; dual-GPU support is still in progress. Listed under "Checked and not passed on" pending upstream stabilization and Linux CUDA packaging.
