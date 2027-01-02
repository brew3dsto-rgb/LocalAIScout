# Static Security Audit — `maternion/SkyCUA-27B-UD-GGUF`

- **Repository:** https://huggingface.co/maternion/SkyCUA-27B-UD-GGUF
- **Audited revision:** `623e157c70da769c2c1abdae2f8812a20cdeb8bd`
- **Audit date:** 2027-01-02 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** GGUF models, a GGUF LoRA adapter and two GGUF vision projectors.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install script or dependency file was found.
- **Network calls & telemetry:** No automatic network calls or telemetry were found in the repository contents.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found. The repository contains no executable scripts.
- **Loading:** Documented curl examples query a local server; documented base64 encoding embeds a local screenshot in a request. llama.cpp does not run the model's policy heads.
