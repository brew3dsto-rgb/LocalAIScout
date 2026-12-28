# Static security audit — NikoDemon80/ComfyUI-H3-Motion-Context v1.1.2

- **Audited:** 2026-12-28
- **Source:** https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context (revision 43e3714)
- **Licence:** GPL-3.0.
- **Repository age and author history:** Repository created 2026-08-07, 1629 stars; owner account created 2026-02-19, 7 public repositories.
- **Release binaries / CI:** Source only; no compiled release binaries.
- **Install scripts and dependencies:** No install-time scripts; pyproject metadata only.
- **Findings:** Diff from v1.0.0 adds no external network endpoints. Unchanged: the browser contacts civitai.com only when the user clicks the LoRA hash lookup. The Story planner can use a user-configured local LLM server or local llama-server. No new dependencies or pickle weights.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
