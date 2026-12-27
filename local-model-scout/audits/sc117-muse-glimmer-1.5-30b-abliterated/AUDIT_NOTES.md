# Static Security Audit — SC117/Muse-Glimmer-1.5-30B-abliterated-UD-GGUF

- **Repository:** https://huggingface.co/SC117/Muse-Glimmer-1.5-30B-abliterated-UD-GGUF
- **Audited revision:** f430eb26bc6600dcba41d976ae8fb922c9b664db
- **Audit date:** 2026-12-27
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Weights:** 10 GGUF files plus one imatrix calibration file. No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, install scripts or dependency manifests.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Details:** Documentation and SHA256SUMS.txt accompany the weights. The card advertises a separate companion desktop app, which is not needed to run the GGUFs and was not audited.
- **Offline first run:** Download only the needed GGUF files, then launch llama.cpp with local files and HF_HUB_OFFLINE=1.
