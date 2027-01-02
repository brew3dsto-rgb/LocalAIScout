# Static security audit — tela-v0.6.4

- **Audited:** 2027-01-02
- **Source:** https://github.com/sfumato-ai/tela (revision 662091f)
- **Licence:** Business Source License 1.1 (source-available; usage grant for individuals and small businesses). H3 weights under the MiniMax-H3 Community License.
- **Repository age and author history:** Repository created 2026-11-29, 3612 stars; owner account (Organization) created 2026-11-17, 5 public repositories.
- **Release binaries / CI:** CI-built. GitHub Actions release workflow succeeded for the v0.6.4 tag, and all release assets were uploaded by github-actions[bot], with SHA256SUMS.txt. The separate continuous integration workflow on the same commit failed.
- **Install scripts and dependencies:** No change to install.sh or install.ps1 since v0.6.3. Build uses CMake; no new external download step was found in the CMake changes.
- **Findings:** Differential review against v0.6.3 plus keyword scans of the release. No new outbound path found in the native engine. Still contacts Hugging Face, Civitai or a user-supplied HTTPS host for URL-based model downloads, fetches the optional preview decoder, and install.sh downloads the release from GitHub. New Modal quantization script and memory-test script are separate tools. No obfuscation found. Uses safetensors and GGUF, and the new MAGI-2 loader rejects pickle files.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. Large release (555 changed files); review focused on security-sensitive added lines in the changes from v0.6.3.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
