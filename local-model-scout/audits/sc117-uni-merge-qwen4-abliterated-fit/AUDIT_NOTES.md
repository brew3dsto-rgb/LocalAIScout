# Static Security Audit — `SC117/Uni-Merge-Qwen4-35B-A3B-General-10in1-abliterated-FIT-GGUF`

- **Repository:** https://huggingface.co/SC117/Uni-Merge-Qwen4-35B-A3B-General-10in1-abliterated-FIT-GGUF
- **Audited revision:** `a5be2bfd15c40dc8d8746094dece3b70e4bc7d11`
- **Audit date:** 2027-01-02 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** Three complete GGUF models and one GGUF vision projector; SHA256SUMS.txt is included. The technical notes state that no pickle checkpoints were published.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install script or dependency file was found.
- **Network calls & telemetry:** No automatic network calls or telemetry were found in the repository contents.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found. The repository contains no executable scripts.
- **Loading:** Direct llama.cpp loading; Strata is an optional alternative.
