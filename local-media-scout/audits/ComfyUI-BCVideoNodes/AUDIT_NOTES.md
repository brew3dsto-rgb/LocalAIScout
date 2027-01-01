# Static security audit — 0xBeycan/ComfyUI-BCVideoNodes v2.8.2

- **Audited:** 2027-01-01
- **Source:** https://github.com/0xBeycan/ComfyUI-BCVideoNodes (revision 1ffa022)
- **Licence:** MIT; individual model licences differ.
- **Repository age and author history:** Repository created 2026-09-13, 4 stars; owner account created 2019-05-16, 40 public repositories. The repository itself is still little used.
- **Release binaries / CI:** Source only; no release binaries. GitHub Actions runs tests and publishes to the Comfy registry.
- **Install scripts and dependencies:** No install hooks. Most speech dependencies are pinned; opencv-python and pyloudnorm are unpinned. The development package.json has no install scripts.
- **Findings:** On first use, nodes automatically download missing models from the author's beycanai Hugging Face repositories (huggingface.co and its hf.co content network). Downloads follow the unpinned main branch, and the reviewed downloader does not verify a content checksum. Existing local files are reused. Speech models are safetensors; optional RVC voice files may be .pth and are read with weights_only=True. No telemetry found. A separate developer script pipes an installer from astral.sh into a shell; normal node installation does not run it.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. 
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
