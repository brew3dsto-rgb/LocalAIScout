# Static security audit — akatz-ai/h3-relay v2.0.5

- **Audited:** 2027-01-01
- **Source:** https://github.com/akatz-ai/h3-relay (revision 2edbd14)
- **Licence:** GPL-3.0, with some vendored code under other open licences; model licences are separate.
- **Repository age and author history:** Repository created 2026-08-18, 76 stars; owner account created 2024-05-19, 57 public repositories.
- **Release binaries / CI:** Source only; no GitHub release binaries. GitHub Actions provides CI and publishing workflows.
- **Install scripts and dependencies:** No install hooks. The normal install needs only av>=17.0.0, which is not fully pinned. Optional ComfyGit environments list additional, mostly well-known dependencies, many unpinned.
- **Findings:** Generation uses local models and does not download the separate upscaler automatically. The optional prompt optimizer sends prompts, and permitted reference media, only to an LLM endpoint supplied by the user, which can be a local server. Aiohttp is otherwise used for ComfyUI's local routes. Cached tensors are read with weights_only=True. No telemetry found; the word telemetry in the vendored caching code refers to local sampling measurements.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. 
- **Matching tiers:** 5090-3090-96gb, 5090, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
