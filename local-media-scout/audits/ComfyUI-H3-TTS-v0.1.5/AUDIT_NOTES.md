# Static security audit — ComfyUI-H3-TTS-v0.1.5

- **Audited:** 2027-01-02
- **Source:** https://github.com/javawock7618/ComfyUI-H3-TTS (revision eacc264)
- **Licence:** MIT; H3 weights under the MiniMax-H3 Community License.
- **Repository age and author history:** Repository created 2026-12-24, 2 stars; owner account (User) created 2025-03-01, 8 public repositories.
- **Release binaries / CI:** Source only; GitHub Actions publishes the pack to the Comfy registry. No prebuilt release binaries.
- **Install scripts and dependencies:** No extra dependencies and no install hooks.
- **Findings:** No external network calls, telemetry, automatic downloads or obfuscated code found. aiohttp is used only for local ComfyUI server routes that report whether the optional CodecOPSD pack is installed. No bundled model weights. Small, new project.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. 
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
