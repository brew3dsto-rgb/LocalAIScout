# Static Security Audit — `genomechan/Agnes-3.1-Flash-abliterated-GSQ-RCO-GGUF`

- **Repository:** https://huggingface.co/genomechan/Agnes-3.1-Flash-abliterated-GSQ-RCO-GGUF
- **Audited revision:** `f35c264b698ca1b29cfe6dea433b4331cad684d8`
- **Audit date:** 2027-01-02 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** GGUF model shards, a shared GGUF embedding table with a .gguf_file extension, and a GGUF vision projector. Tensor-allocation files are plain text.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install script or dependency file was found.
- **Network calls & telemetry:** No automatic network calls or telemetry were found in the repository contents.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found. The repository contains no executable scripts.
- **Loading:** Direct llama.cpp loading.
