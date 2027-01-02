# Static Security Audit — `etemiz/Ostrich-27B-270101-Qwen3.8-Abliterated-GGUF`

- **Repository:** https://huggingface.co/etemiz/Ostrich-27B-270101-Qwen3.8-Abliterated-GGUF
- **Audited revision:** `fe98afab0a4d87e2c212963463338c71d35831c3`
- **Audit date:** 2027-01-02 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** Four GGUF files.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install script or dependency file was found.
- **Network calls & telemetry:** No automatic network calls or telemetry were found in the repository contents.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found. The repository contains no executable scripts.
- **Loading:** Direct llama.cpp loading.
