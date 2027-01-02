# Static security audit — ComfyUI-StrataRing-v0.1.11

- **Audited:** 2027-01-02
- **Source:** https://github.com/alexeyvolkoff/ComfyUI-StrataRing (revision 5fa2310)
- **Licence:** Apache-2.0; model weights retain their own licences.
- **Repository age and author history:** Repository created 2026-12-08, 47 stars; owner account (User) created 2013-09-25, 18 public repositories.
- **Release binaries / CI:** Node pack is source only. GitHub Actions builds an optional cloud container image; that image is not needed for local use.
- **Install scripts and dependencies:** No extra Python dependencies and no custom build hooks.
- **Findings:** The node loads only its own node module. No network calls found in the node or streaming code; telemetry mentions refer to local runtime logs. Separate deploy/ scripts, used for cloud provisioning, download models from Hugging Face and packages from GitHub, PyTorch and other hosts; do not run those for local use. No obfuscation found.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. 
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
