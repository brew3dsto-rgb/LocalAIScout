# Static security audit — SC117/Muse-Glimmer-1.5-30B-abliterated-UD-GGUF

- **Audited:** 2026-12-28
- **Source:** https://huggingface.co/SC117/Muse-Glimmer-1.5-30B-abliterated-UD-GGUF (revision f430eb2)
- **Licence:** Apache-2.0.
- **Repository age and author history:** Model repository created 2026-12-26; publisher account created 2026-04-25, 54 public models.
- **Release binaries / CI:** No release binaries; model weights only.
- **Install scripts and dependencies:** No install scripts or dependencies.
- **Findings:** GGUF weights and documentation only; no executable code. SHA-256 checksums are published. Hugging Face scan shows no issues.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
