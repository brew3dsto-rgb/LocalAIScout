# Static Security Audit — `qmint-ai/Agnes-3.1-Flash-GGUF`

- **Repository:** https://huggingface.co/qmint-ai/Agnes-3.1-Flash-GGUF
- **Audited revision:** `531ae86e4bd41dab91a4bc23bc01b360ac5c64c9`
- **Audit date:** 2027-01-01 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights and media were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** Five two-shard GGUF quantizations and a GGUF vision projector. Other assets are images and an MP4 demo.
- **Optional evaluation script:** eval/mcnemar.py uses only argparse, json, math and pathlib to read local evaluation results and print statistics. It is not needed for inference.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install script or dependency file was found.
- **Network calls & telemetry:** No network calls or telemetry were found in the repository contents.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found.
- **Loading:** Complete GGUF files load directly in llama.cpp; no custom code or trust_remote_code is required.
