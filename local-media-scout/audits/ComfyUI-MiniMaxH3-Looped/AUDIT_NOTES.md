# Static security audit — hibalos/ComfyUI-MiniMaxH3-Looped 0.1.0

- **Audited:** 2026-12-28
- **Source:** https://github.com/hibalos/ComfyUI-MiniMaxH3-Looped (revision baa1e98)
- **Licence:** Apache-2.0 (code); weights under the MiniMax-H3 Community License (the README notes territorial exclusions, including the US; check eligibility).
- **Repository age and author history:** Repository created 2026-12-28, 0 stars; owner account created 2026-11-21, 10 public repositories.
- **Release binaries / CI:** Source only; no compiled release binaries.
- **Install scripts and dependencies:** No install-time scripts or build hooks found; no extra dependencies.
- **Findings:** ComfyUI node code has no network calls or automatic downloads; adapters are downloaded by a manual command pinned to a Hugging Face revision. The optional Colab notebook downloads files and reloads its own saved .pt files with unrestricted torch.load; do not use that notebook locally. Very new repository and a recently created author account.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
