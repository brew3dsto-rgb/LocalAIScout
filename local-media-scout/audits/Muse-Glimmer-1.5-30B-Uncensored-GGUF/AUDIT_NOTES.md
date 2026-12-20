# Audit: AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF (2026-12-19)

Static metadata and file-list audit on an isolated box (weights not executed). **A static audit is not a guarantee.**

- **Repo:** https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF (created 2026-12-18 5:33 PM ET, updated 2026-12-19 4:30 AM ET)
- **Base model:** https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (Apache 2.0)
- **Licence:** Apache 2.0
- **Author history:** Established HuggingFace GGUF quantizer (`AtomicChat`); 162 likes and 58,407 downloads on this repository at audit time.
- **Release binaries:** None; model weights only.

## Findings
- **File inventory:** Pure GPT-Generated Unified Format (`.gguf`) files only (`IQ2_XXS` 7.96 GB through `Q8_0` 29.61 GB, rank-1 `LoRA.gguf` 0.01 GB, and vision projectors `mmproj-*-BF16.gguf` / `F16.gguf` 3.85 GB) plus `README.md` and `.gitattributes`.
- **Pickle / code safety:** Zero Python scripts, zero install hooks, zero pickle weight files (`.pt`, `.ckpt`, `.bin`), and zero network code.
- **Notes:** Experimental refusal-direction edit (abliteration) baked into the GGUF weights. Verify output quality and JSON schema adherence locally before production use.

## Verdict: clean
Download the desired `.gguf` (and `mmproj-*.gguf` if using vision) and run `llama-server` or Ollama offline with `unshare -rn` or `firejail --net=none`.
