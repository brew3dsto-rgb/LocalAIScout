# Static security audit — knoic/ComfyUI-MiniMaxH3-PrefixStream v2.11.2

- **Audited:** 2027-01-01
- **Source:** https://github.com/knoic/ComfyUI-MiniMaxH3-PrefixStream (revision 8e55f1b)
- **Licence:** MIT; H3 weights under the MiniMax-H3 Community License.
- **Repository age and author history:** Repository created 2026-09-07, 568 stars; owner account created 2018-06-20, 21 public repositories.
- **Release binaries / CI:** Source only; no release binaries. The only workflow publishes the pack to the Comfy registry.
- **Install scripts and dependencies:** No install hooks. Dependencies are torch>=2.1.0, safetensors>=0.4.0 and pillow>=10.0.0, all well-known packages with lower bounds only.
- **Findings:** No external network calls, telemetry or automatic downloads found. Latent files prefer safetensors. The upscaler still loads legacy non-safetensors files with unrestricted torch.load (weights_only=False), and legacy latent fallbacks also use torch.load; use only safetensors or locally created latent files.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. 
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
