# Static security audit — Spark-H3-v0.2.2

- **Audited:** 2027-01-02
- **Source:** https://github.com/zechengtang/Spark-H3 (revision f5dee70)
- **Licence:** Apache-2.0 for the code; H3 weights under the MiniMax-H3 Community License.
- **Repository age and author history:** Repository created 2026-09-15, 253 stars; owner account (User) created 2020-08-19, 12 public repositories.
- **Release binaries / CI:** Not CI-built as far as the repository shows. Release archives were uploaded by the author; the only workflows deploy a blog and publish to the Comfy registry. SHA256SUMS.txt is provided separately.
- **Install scripts and dependencies:** Manual comfyui/install.py downloads and installs the matching backend. Standard setuptools build backend. Most dependencies are common packages with unpinned lower bounds; no likely typosquats found.
- **Findings:** No network calls found in the ComfyUI attention node or sparse-attention code. At manual install, the installer queries api.github.com and downloads the release archive from GitHub; if no matching package exists, it clones Comfy-Org/comfy-kitchen from GitHub and builds it. Restoring legacy packages can also contact PyPI for comfy-kitchen. Downloads of release archives are not checked against the published checksum file. Bundled adapter is safetensors. No telemetry found.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. 
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
