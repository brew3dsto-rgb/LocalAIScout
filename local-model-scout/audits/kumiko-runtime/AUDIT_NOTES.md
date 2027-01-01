# Static Security Audit — `Altena-Works/kumiko-runtime`

- **Repository:** https://github.com/Altena-Works/kumiko-runtime
- **Audited revision:** b3345f187d2e9bbabb08b4d0db8ce7d55a71d329 (v5.0.0)
- **Audit date:** 2027-01-01 (America/New_York)
- **Licence:** MIT
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights and media were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `rejected`

## Findings
- **Unsafe weight loading:** krt/pclq_runtime.py loads layer checkpoints, overlays, normalization weights and runtime caches with torch.load(..., weights_only=False). Untrusted pickle data can execute arbitrary code during loading.
- **Published weights:** The accompanying 4ltena/Muse-Glimmer-1.5-30B-PCLQ repository contains 54 .pt weight files (about 12.62 GB) and no safetensors model weights.
- **Network calls & telemetry:** The server provides a local HTTP gateway. Optional per-request speed and audit logging writes to a local JSONL file. No external telemetry was found.
- **Install hooks & dependencies:** Standard setuptools packaging without a custom install hook. Dependencies use lower bounds only (numpy, torch, transformers, safetensors). The Linux build script compiles native libraries locally.
- **Obfuscation & binaries:** No prebuilt executables or obvious obfuscated payloads were found. Seven bundled .bin files are described as quantization lookup tables.
- **Conclusion:** Not recommended because unsafe deserialization is part of the normal loading path. No intentional malicious behavior was identified.
