# Static security audit — IHaBiS02/ComfyUI-FITQ 2.0 (361d629)

- **Audited:** 2026-12-28
- **Source:** https://github.com/IHaBiS02/ComfyUI-FITQ (revision 361d629)
- **Licence:** Apache-2.0.
- **Repository age and author history:** Repository created 2026-12-12, 10 stars; owner account created 2023-12-04, 31 public repositories.
- **Release binaries / CI:** Source only; no compiled release binaries.
- **Install scripts and dependencies:** Standard setuptools build with no custom hooks. Dependencies: torch, numpy, safetensors, comfy-kitchen, with lower bounds only.
- **Findings:** ComfyUI runtime compiles local kernels and loads safetensors. Separate optional cloud and benchmark scripts download models from huggingface.co and can stop rented instances through console.vast.ai; they are not needed for local use. No telemetry found.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
