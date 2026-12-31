# Static Security Audit — smoothovalrock/Gemma-4-26B-A4B-Plato-v1-Heretic-Uncensored-GGUF

- **Repository:** https://huggingface.co/smoothovalrock/Gemma-4-26B-A4B-Plato-v1-Heretic-Uncensored-GGUF
- **Audited revision:** 048cbe535162834b4aefd5d34dc95abb8e284166
- **Audit date:** 2026-12-31 (America/New_York)
- **Licence:** MITNC-1.0 for the publisher changes; upstream Gemma 4 base weights Apache 2.0
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Files:** Ten GGUF files, including the new Plato v2 weights, toggle LoRA, vision projector and MTP draft. New optional C++/CUDA helper harvest_gemma4_3gate.cpp reads and writes local files through ggml/llama; no network or process-launch calls were found. It is not needed for inference. No script or event-handler elements were found in the SVG image.
- **Weights:** No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install scripts or bundled dependency manifests in the repository.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Caveat:** Benchmark and quality claims on the model card are the publisher's own.
- **Offline first run:** Download only the needed files, then launch with local files and HF_HUB_OFFLINE=1.

## Previous audit (2026-12-27) — — smoothovalrock/Gemma-4-26B-A4B-Plato-v1-Heretic-Uncensored-GGUF

- **Repository:** https://huggingface.co/smoothovalrock/Gemma-4-26B-A4B-Plato-v1-Heretic-Uncensored-GGUF
- **Audited revision:** 15fe327b25e052f015f73690322ae063e1f94ba8
- **Audit date:** 2026-12-27
- **Licence:** Card tagged Apache 2.0; repository LICENSE applies MITNC-1.0 to the author's deltas
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

### Verdict: clean

### Findings
- **Weights:** 4 GGUF files (two model builds, toggle LoRA, vision projector). No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, install scripts or dependency manifests.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Details:** The only additional active-content-capable file is hero_uncensored.svg; no script, event-handler or external-link elements were found in it.
- **Offline first run:** Download only the needed GGUF files, then launch llama.cpp with local files and HF_HUB_OFFLINE=1.
