# Static Security Audit — Ash-Eriga/Inkling-2-Mini-Thinkingless-GGUF

- **Repository:** https://huggingface.co/Ash-Eriga/Inkling-2-Mini-Thinkingless-GGUF
- **Audited revision:** aa4c6548d0b6da0ad8a0d250276aebd72308116c
- **Audit date:** 2026-12-27
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Weights:** 17 GGUF files (model builds, vision projectors, draft model, adapters). No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, install scripts or dependency manifests.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Details:** Only README and .gitattributes accompany the weights and banner. The separate base safetensors repository was checked by file listing only (safetensors and tokenizer data; no Python files).
- **Offline first run:** Download only the needed GGUF files, then launch llama.cpp with local files and HF_HUB_OFFLINE=1.
