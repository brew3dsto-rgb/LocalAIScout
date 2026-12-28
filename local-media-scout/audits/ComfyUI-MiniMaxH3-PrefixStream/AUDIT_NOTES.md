# Static security audit — knoic/ComfyUI-MiniMaxH3-PrefixStream v2.10.0

- **Audited:** 2026-12-28
- **Source:** https://github.com/knoic/ComfyUI-MiniMaxH3-PrefixStream (revision 11172a1)
- **Licence:** MIT; H3 weights under the MiniMax-H3 Community License.
- **Repository age and author history:** Repository created 2026-09-07, 511 stars; owner account created 2018-06-20, 21 public repositories.
- **Release binaries / CI:** No release binaries; GitHub Actions publishes the pack to the Comfy registry.
- **Install scripts and dependencies:** No install-time scripts. Dependencies are the well-known packages torch, safetensors and pillow, with lower bounds only.
- **Findings:** No external network calls, telemetry or automatic downloads found. Latent files load as safetensors. The upscaler also accepts legacy .pth files and loads those with unrestricted torch.load (weights_only=False), so use only safetensors upscalers.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
