# Static Security Audit — shpongleholic/Qwen4-35B-A3B-Guillotine-160E-GGUF

- **Repository:** https://huggingface.co/shpongleholic/Qwen4-35B-A3B-Guillotine-160E-GGUF
- **Audited revision:** 04186f27761c31e04235002693faed96f8922b2f
- **Audit date:** 2026-12-27
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Weights:** 2 GGUF shards (model core and Engram/PLE table). No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, install scripts or dependency manifests.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Details:** The .prof expert profile is numeric text and the .guillotine.json file is JSON. The separate pruning tool linked from the card is not needed for inference and was not audited.
- **Offline first run:** Download only the needed GGUF files, then launch llama.cpp with local files and HF_HUB_OFFLINE=1.
