# Static Security Audit — `chleba/breadchonk-nano-95b`

- **Repository:** https://huggingface.co/chleba/breadchonk-nano-95b
- **Audited revision:** `d04481f258c07987b3c3326d0aabc6c513f8a447`
- **Audit date:** 2027-01-02 (America/New_York)
- **Licence:** Mistral 5 Ecosystem Open-Weight License
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** Four consolidated safetensors shards, tokenizer data and a decorative PNG.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install script or dependency file was found.
- **Network calls & telemetry:** No automatic network calls or telemetry were found in the repository contents.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found. The repository contains no executable scripts.
- **Loading:** The telemetry mention refers only to the monitoring dashboard of the optional BreadGin runtime. BreadGin and its separate installer were not audited; use a standard engine.
