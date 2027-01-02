# Static Security Audit — `openmetalio/Muse-Glimmer-1.5-30B-NVFP4`

- **Repository:** https://huggingface.co/openmetalio/Muse-Glimmer-1.5-30B-NVFP4
- **Audited revision:** `acb3cdc648e6f51566ab48d7270ea33c24f66c88`
- **Audit date:** 2027-01-02 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** Safetensors language-model and vision weights.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install script or dependency file was found.
- **Network calls & telemetry:** No automatic network calls or telemetry were found in the repository contents.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found. The repository contains no executable scripts.
- **Loading:** Configuration and chat template contain no custom-code mapping. The SVG logo contains no scripts or embedded frames. vLLM 0.36.0 needs a manual embedding fix documented in the card.
