# Static security audit — pytraveler/MiniMax-H3-Prompt-Extend-Gemma4-E4B-GGUF

- **Audited:** 2026-12-28
- **Source:** https://huggingface.co/pytraveler/MiniMax-H3-Prompt-Extend-Gemma4-E4B-GGUF (revision 5654457)
- **Licence:** Apache-2.0.
- **Repository age and author history:** Model repository created 2026-12-27; publisher account created 2025-03-29, 10 public models.
- **Release binaries / CI:** No release binaries; model weights only.
- **Install scripts and dependencies:** Example uses only the Python standard library; no install scripts.
- **Findings:** Weights are GGUF with published SHA-256 checksums. The example CLI downloads checksum-pinned prompt templates from huggingface.co unless given a local folder; prompts and images go only to the local llama-server. Hugging Face had not finished its own file scan at audit time.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
