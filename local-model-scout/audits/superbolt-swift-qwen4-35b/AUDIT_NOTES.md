# Static Security Audit — `superbolt-labs/Swift-Qwen4-35B-A3B-GGUF`

- **Repository:** https://huggingface.co/superbolt-labs/Swift-Qwen4-35B-A3B-GGUF
- **Audited:** 2026-12-28 (metadata, README, and full file manifest inspection via Hugging Face API; no files executed). **A static audit is not a guarantee.**
- **Licence:** Apache 2.0

## Verdict: `clean`

## Findings
- **Weights-only repository:** Contains 10 `.gguf` files (7 dynamic imatrix builds from `SB-IQ3_XXS` to `SB-Q8_0`, `mmproj`, `mtp`, and `model.imatrix.gguf`) plus README/assets. Zero `.py`, `.sh`, `.pt`/`.pkl`, or binary executables.
- **No custom code:** Load directly with `llama.cpp`; no `trust_remote_code` required.
