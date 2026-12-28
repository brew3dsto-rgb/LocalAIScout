# Static security audit — ukr8b3g-cmyk/ComfyUI-H3-Continuum v4.0.0

- **Audited:** 2026-12-28
- **Source:** https://github.com/ukr8b3g-cmyk/ComfyUI-H3-Continuum (revision f0af78b)
- **Licence:** MIT; model weights have their own licences.
- **Repository age and author history:** Repository created 2026-08-10, 345 stars; owner account created 2025-10-05, 66 public repositories.
- **Release binaries / CI:** Release ZIP is a source package built by GitHub Actions after tests, with SHA256SUMS; no compiled binaries.
- **Install scripts and dependencies:** No install-time scripts or build hooks found; no extra dependencies.
- **Findings:** No external network calls, telemetry or automatic downloads found; HTTP routes are local ComfyUI storage APIs. Only bundled weights are safetensors test fixtures. The optional Accelerator is a separate project and was not audited here.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
