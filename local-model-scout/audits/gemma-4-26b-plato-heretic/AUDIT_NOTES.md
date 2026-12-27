# Static Security Audit — smoothovalrock/Gemma-4-26B-A4B-Plato-v1-Heretic-Uncensored-GGUF

- **Repository:** https://huggingface.co/smoothovalrock/Gemma-4-26B-A4B-Plato-v1-Heretic-Uncensored-GGUF
- **Audited revision:** 15fe327b25e052f015f73690322ae063e1f94ba8
- **Audit date:** 2026-12-27
- **Licence:** Card tagged Apache 2.0; repository LICENSE applies MITNC-1.0 to the author's deltas
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Weights:** 4 GGUF files (two model builds, toggle LoRA, vision projector). No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, install scripts or dependency manifests.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Details:** The only additional active-content-capable file is hero_uncensored.svg; no script, event-handler or external-link elements were found in it.
- **Offline first run:** Download only the needed GGUF files, then launch llama.cpp with local files and HF_HUB_OFFLINE=1.
