# Static security audit — javawock7618/ComfyUI-H3-TTS v0.1.3

- **Audited:** 2026-12-28
- **Source:** https://github.com/javawock7618/ComfyUI-H3-TTS (revision e5c049b)
- **Licence:** MIT; H3 weights under the MiniMax-H3 Community License.
- **Repository age and author history:** Repository created 2026-12-24, 2 stars; owner account created 2025-03-01, 8 public repositories.
- **Release binaries / CI:** No release binaries; GitHub Actions publishes to the Comfy registry.
- **Install scripts and dependencies:** No install-time scripts or build hooks found; no extra dependencies.
- **Findings:** No network calls, telemetry, automatic downloads, obfuscation or bundled weights. The only exec matches are regular-expression calls in the browser script.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
