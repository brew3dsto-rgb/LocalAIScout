# Static security audit — Lomchat/minimax-h3-fast-cpp v2.0

- **Audited:** 2026-12-28
- **Source:** https://github.com/Lomchat/minimax-h3-fast-cpp (revision fc9b5db)
- **Licence:** MIT.
- **Repository age and author history:** Repository created 2026-12-25, 0 stars; owner account created 2021-10-10, 21 public repositories.
- **Release binaries / CI:** Source only; no compiled release binaries.
- **Install scripts and dependencies:** No install-time scripts for the core patches; optional web requirements are unpinned.
- **Findings:** Diff since the 2026-12-25 audit changes 7 files and adds no network endpoints. Unchanged: the merge script contacts huggingface.co only when given repository IDs instead of local paths. Optional Modal/web folders are for cloud deployment.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
