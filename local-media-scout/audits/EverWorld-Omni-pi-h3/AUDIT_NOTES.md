# Static security audit — Chillarmo/EverWorld-Omni-pi-h3

- **Audited:** 2027-01-01
- **Source:** https://huggingface.co/Chillarmo/EverWorld-Omni-pi-h3 (revision 26032c0)
- **Licence:** MiniMax-H3 Community License; the model card says its territory excludes the EU, UK, South Korea and the United States. Check eligibility before use.
- **Repository age and author history:** Model repository created 2026-12-31, 0 likes; the author account has 21 public models. Account creation date was not available.
- **Release binaries / CI:** Model repository; no release binaries or CI in the repository.
- **Install scripts and dependencies:** No dependency file or install hooks. The converter imports numpy, torch and the installed ComfyUI package comfy_kitchen.
- **Findings:** Both distributed adapters are safetensors, and ComfyUI loads them from local files. The optional conversion script reads source models from Hugging Face only when local files are not supplied; with local inputs it makes no network calls. It uses no pickle loading. No install scripts found. Hugging Face security scans of the weights were still queued.
- **Scope of scan:** The model card and any included scripts were checked for network calls, telemetry, install hooks, obfuscation, dynamic execution, dependencies, automatic downloads and weight formats. Large weight files were checked through repository metadata, not downloaded. 
- **Matching tiers:** 5090-3090-96gb, 5090, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
