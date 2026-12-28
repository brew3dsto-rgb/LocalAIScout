# Static security audit — HikariDawn/CodecOPSD-H3-Ref2VA v1.5

- **Audited:** 2026-12-28
- **Source:** https://huggingface.co/HikariDawn/CodecOPSD-H3-Ref2VA (revision c2b05da)
- **Licence:** MiniMax-H3 Community License (weights); Apache-2.0 (code).
- **Repository age and author history:** Model repository created 2026-11-23; publisher account created 2023-08-29, 8 public models.
- **Companion code:** https://github.com/Kiteretsu77/CodecOPSD (commit 2def493); repository created 2026-11-22; owner account created 2020-10-22, 68 public repositories.
- **Release binaries / CI:** Prebuilt codec wheels are attached to GitHub releases; no CI workflow was found in the audited tree, so their build provenance is unverified.
- **Install scripts and dependencies:** Standard setuptools build. ComfyUI requirements include a direct GitHub wheel URL; the standalone package pins torch 2.8.0, so do not install the standalone package into ComfyUI.
- **Findings:** Adapter weights are safetensors; Hugging Face scan shows no issues. The separate download command fetches models from huggingface.co. Installing the ComfyUI requirements pulls a prebuilt codec-reader wheel directly from github.com/Kiteretsu77/CodecOPSD releases; that URL has no pinned hash. No telemetry found.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
