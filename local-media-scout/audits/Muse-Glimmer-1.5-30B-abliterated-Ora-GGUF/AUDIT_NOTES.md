# Static security audit — SC117/Muse-Glimmer-1.5-30B-abliterated-Ora-GGUF

- **Audited:** 2027-01-01
- **Source:** https://huggingface.co/SC117/Muse-Glimmer-1.5-30B-abliterated-Ora-GGUF (revision e171051)
- **Licence:** Apache-2.0.
- **Repository age and author history:** Model repository created 2026-12-31, 8 likes; the author account has 60 public models. Account creation date was not available.
- **Release binaries / CI:** Model and script repository; no release binaries or CI in the repository.
- **Install scripts and dependencies:** No dependencies declared; loading uses an existing llama.cpp.
- **Findings:** Runnable models are GGUF with published SHA-256 checksums. The optional Python patcher uses only the standard library and contains no network calls. The optional .bin files are custom SPDELTA1 patches, not pickle checkpoints; prefer the full GGUF files. No install scripts found. Hugging Face scans were queued for some files.
- **Scope of scan:** The model card and any included scripts were checked for network calls, telemetry, install hooks, obfuscation, dynamic execution, dependencies, automatic downloads and weight formats. Large weight files were checked through repository metadata, not downloaded. 
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
