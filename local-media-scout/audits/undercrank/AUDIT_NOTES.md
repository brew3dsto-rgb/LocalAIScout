# Static security audit — NexPrior/undercrank 0.2.1

- **Audited:** 2026-12-28
- **Source:** https://github.com/NexPrior/undercrank (revision 3c6885e)
- **Licence:** MIT; H3 weights under the MiniMax-H3 Community License.
- **Repository age and author history:** Repository created 2026-12-26, 1 stars; owner account created 2026-10-16, 3 public repositories.
- **Release binaries / CI:** Source only; no compiled release binaries.
- **Install scripts and dependencies:** CMake build from source; no install-time download hooks found.
- **Findings:** No network calls, telemetry, automatic downloads, obfuscation or bundled weights found in the source tree. Very new repository with little community review.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5090-3090-96gb, 5090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
