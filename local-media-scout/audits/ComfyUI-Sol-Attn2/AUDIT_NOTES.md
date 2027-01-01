# Static security audit — ComfyUI-Sol-Attn2

- **Audited:** 2027-01-01
- **Source:** https://github.com/GavChap/ComfyUI-Sol-Attn2 (revision bd4d43f)
- **Licence:** Apache-2.0 for the node; NVIDIA kernels are installed separately.
- **Repository age and author history:** Repository created 2026-12-31, 6 stars; owner account created 2011, 33 public repositories.
- **Release binaries / CI:** Source only; no releases or prebuilt binaries. Kernels compile locally on first use.
- **Install scripts and dependencies:** No install hooks in the node. One dependency, pinned to an official NVIDIA Git commit; the upstream package uses standard setuptools with no custom build hook declared.
- **Findings:** The single node file contains no network calls, telemetry, dynamic code execution or model downloads. Its only dependency pins NVIDIA's official NVlabs/Sana repository to a specific commit. The NVIDIA entry module was also read; it selects and compiles local CUDA kernels.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. Upstream kernel submodules were not exhaustively reviewed.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
