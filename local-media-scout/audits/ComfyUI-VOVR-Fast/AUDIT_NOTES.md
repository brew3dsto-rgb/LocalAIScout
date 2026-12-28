# Static security audit — FireIce096/ComfyUI-VOVR-Fast 1.0.0

- **Audited:** 2026-12-28
- **Source:** https://github.com/FireIce096/ComfyUI-VOVR-Fast (revision 2105008)
- **Licence:** MIT (node pack and upstream VOVR).
- **Repository age and author history:** Repository created 2026-12-25, 0 stars; owner account created 2026-08-05, 3 public repositories.
- **Release binaries / CI:** Source only; no compiled release binaries.
- **Install scripts and dependencies:** No install-time scripts or build hooks found; no extra dependencies.
- **Findings:** No network calls, telemetry, automatic downloads or obfuscation found. All recommended weights are safetensors. The loader also accepts legacy .pt checkpoints through ComfyUI; use the safetensors files.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
