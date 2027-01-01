# Static Security Audit — `Me-Daniel/Agnes-3.1-Pro-GGUF`

- **Repository:** https://huggingface.co/Me-Daniel/Agnes-3.1-Pro-GGUF
- **Audited revision:** `6df1153d753445f1e280a67f664dd8599cfd0c29`
- **Audit date:** 2027-01-01 (America/New_York)
- **Licence:** Qwen Community License 1.0
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights and media were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** Two three-shard GGUF builds and a GGUF vision projector. A test binary added earlier in the repository history was removed before the weights were published and is absent from this revision.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install script or dependency file was found.
- **Network calls & telemetry:** No network calls or telemetry were found in the repository contents.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found.
- **Loading:** Complete GGUF files load directly in llama.cpp; no custom code or trust_remote_code is required.
