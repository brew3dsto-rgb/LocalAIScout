# Static security audit — seppia-v0.9.0

- **Audited:** 2027-01-02
- **Source:** https://github.com/sfumato-ai/seppia (revision fd672f6)
- **Licence:** Business Source License 1.1 (source-available; usage grant for individuals, non-commercial use and small businesses).
- **Repository age and author history:** Repository created 2026-12-02, 1388 stars; owner account (Organization) created 2026-11-17, 5 public repositories.
- **Release binaries / CI:** CI-built. GitHub Actions release workflow succeeded for v0.9.0; all assets were uploaded by github-actions[bot], with SHA256SUMS.txt.
- **Install scripts and dependencies:** install.sh downloads the release from GitHub. CMake build; no external build-time downloads found in the root CMake file.
- **Findings:** No telemetry transmission found; metrics are exposed by the local server. The server can fetch remote image URLs supplied in chat requests (allowed unless disabled). seppia bench downloads a benchmark dataset from Hugging Face, and install.sh downloads releases from GitHub. Hugging Face model identifiers are read from the local cache. No obfuscation found; bundled binary data includes test fixtures and a model shortlist.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. Scanned the full tracked source and reviewed installer, build, release workflow and network-related code.
- **Matching tiers:** 5090-3090-96gb, 5090, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
