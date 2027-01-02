# Static security audit — ril-encoder-swap

- **Audited:** 2027-01-02
- **Source:** https://github.com/Logical-Cube/ril-encoder-swap (revision 19237d6)
- **Licence:** MIT for the node; Apache-2.0 for the adapter files; H3 weights under the MiniMax-H3 Community License.
- **Repository age and author history:** Repository created 2027-01-01, 0 stars; owner account (User) created 2023-03-15, 4 public repositories.
- **Release binaries / CI:** Source only; no releases, release binaries or workflows.
- **Install scripts and dependencies:** No dependency list, installer or install hook; uses ComfyUI's existing environment.
- **Findings:** Single node file. No network calls, telemetry, subprocesses or automatic downloads. Loads only local safetensors files and rejects other encoder formats. Repository is one day old and had no stars at audit time.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. 
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
