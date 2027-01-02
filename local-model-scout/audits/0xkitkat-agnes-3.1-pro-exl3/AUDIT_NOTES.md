# Static Security Audit — `0xKitkat/Agnes-3.1-Pro-EXL3-3.0bpw`

- **Repository:** https://huggingface.co/0xKitkat/Agnes-3.1-Pro-EXL3-3.0bpw
- **Audited revision:** `3fc28a81519dfc56ade2df2916fd66698b5e0133`
- **Audit date:** 2027-01-02 (America/New_York)
- **Licence:** Qwen Community License 1.0
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** EXL3 safetensors, including a separate safetensors n-gram table; SHA256SUMS is included.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install script or dependency file was found.
- **Network calls & telemetry:** No automatic network calls or telemetry were found in the repository contents.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found. The repository contains no executable scripts.
- **Loading:** processor_config.json retains auto_map references to Agnes Pro processor modules, although those Python modules are not present in the repository. Do not enable trust_remote_code. The exec() text match is a description of a test case.
