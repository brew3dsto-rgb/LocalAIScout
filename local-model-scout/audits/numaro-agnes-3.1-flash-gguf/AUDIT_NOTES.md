# Static Security Audit — `Numaro/Agnes-3.1-Flash-NumaroQ-GGUF`

- **Repository:** https://huggingface.co/Numaro/Agnes-3.1-Flash-NumaroQ-GGUF
- **Audited revision:** `b4cd2d734fef55bc2473941fea6d7a5e1d81722d`
- **Audit date:** 2027-01-01 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights and media were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** Seven two-shard GGUF quantizations and two GGUF vision projectors. Other files are documentation and image assets.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install script or dependency file was found.
- **Network calls & telemetry:** No network calls or telemetry were found in the repository contents.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found.
- **Loading:** Complete GGUF files load directly in llama.cpp; no custom code or trust_remote_code is required.
