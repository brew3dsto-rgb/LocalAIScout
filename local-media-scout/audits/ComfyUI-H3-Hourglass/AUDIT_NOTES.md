# Static security audit — alisson-anjos/ComfyUI-H3-Hourglass 1.1.0

- **Audited:** 2026-12-28
- **Source:** https://github.com/alisson-anjos/ComfyUI-H3-Hourglass (revision 0c245ab)
- **Licence:** GPL-3.0.
- **Repository age and author history:** Repository created 2026-12-25, 34 stars; owner account created 2022-11-01, 50 public repositories.
- **Release binaries / CI:** No release binaries; GitHub Actions publishes to the Comfy registry.
- **Install scripts and dependencies:** No install-time scripts or build hooks found; no extra dependencies.
- **Findings:** No network calls, telemetry or automatic downloads. The bundled face probe is safetensors. No install hooks.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
