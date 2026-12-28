# Static Security Audit — `Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-V2-GGUF` & Companion `GSQ-RCO` V2

- **Repositories:**
  - https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-V2-GGUF
  - https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-GSQ-RCO-CHiPS-Abliterated-V2-GGUF
- **Audited:** 2026-12-28 (metadata and full file manifest inspection via Hugging Face API; no files executed). **A static audit is not a guarantee.**
- **Licence:** Apache 2.0

## Verdict: `clean`

## Findings
- **Weights-only repositories:** Both repositories contain only `.gguf` weight files and Markdown/metadata files. Zero Python scripts (`.py`), shell scripts (`.sh`), pickle files (`.pt`/`.pkl`), or prebuilt binaries.
- **No custom code:** No `trust_remote_code` is required; load directly with `llama.cpp`.
