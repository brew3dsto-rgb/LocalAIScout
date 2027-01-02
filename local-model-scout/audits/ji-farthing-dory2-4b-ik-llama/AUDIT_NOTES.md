# Static Security Audit — `ji-farthing/Nemotron-Labs-Dory2.0-4B-ik-llama-GGUF`

- **Repository:** https://huggingface.co/ji-farthing/Nemotron-Labs-Dory2.0-4B-ik-llama-GGUF
- **Audited revision:** `c22c6dcb4c037bb4a03f00dc325f113416628703`
- **Audit date:** 2027-01-02 (America/New_York)
- **Licence:** OpenMDW 1.1
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** Two GGUF files with published SHA-256 hashes.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install script or dependency file was found.
- **Network calls & telemetry:** No automatic network calls or telemetry were found in the repository contents.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found. The repository contains no executable scripts.
- **Loading:** Requires an ik_llama.cpp build containing Dory 2.0 support.
