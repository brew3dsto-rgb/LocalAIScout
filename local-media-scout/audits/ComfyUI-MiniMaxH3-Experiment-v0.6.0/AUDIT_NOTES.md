# Static security audit — ComfyUI-MiniMaxH3-Experiment-v0.6.0

- **Audited:** 2027-01-02
- **Source:** https://github.com/Kentskooking/ComfyUI-MiniMaxH3-Experiment (revision c58ca9b)
- **Licence:** MIT; H3 weights under the MiniMax-H3 Community License.
- **Repository age and author history:** Repository created 2026-11-01, 153 stars; owner account (User) created 2023-11-22, 8 public repositories.
- **Release binaries / CI:** Source-only release; GitHub Actions publishes the pack to the Comfy registry. No prebuilt release binaries.
- **Install scripts and dependencies:** No custom install hooks. Dependencies numpy, scipy and Pillow are common packages with unpinned or minimum-only versions; no likely typosquats found.
- **Findings:** Continuation state is stored as safetensors. No automatic model downloads or telemetry found. Separate optional Gemini nodes send image pairs and prompts to Google Gemini (generativelanguage.googleapis.com), either directly with an API key or through Comfy's paid partner service, to describe motion between frames. Do not use those nodes for fully local work; the continuation nodes are local.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. 
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
