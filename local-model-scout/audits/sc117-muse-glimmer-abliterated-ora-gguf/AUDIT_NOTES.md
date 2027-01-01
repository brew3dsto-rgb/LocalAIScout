# Static Security Audit — `SC117/Muse-Glimmer-1.5-30B-abliterated-Ora-GGUF`

- **Repository:** https://huggingface.co/SC117/Muse-Glimmer-1.5-30B-abliterated-Ora-GGUF
- **Audited revision:** `e171051db2aa0c29155195898f2f6f9c8db2880d`
- **Audit date:** 2027-01-01 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights and media were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** Two complete GGUF models and a GGUF DFlash drafter. Optional delta/*.bin files are raw binary weight patches.
- **Optional patch script:** delta/apply_ora_patch.py imports only Python standard-library modules, edits local files, checks SHA-256 hashes and can replace files in place. Downloading a complete GGUF avoids running it.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install script or dependency file was found.
- **Network calls & telemetry:** No network calls or telemetry were found in the repository contents.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found.
- **Loading:** Complete GGUF files load directly in llama.cpp; no custom code or trust_remote_code is required.
