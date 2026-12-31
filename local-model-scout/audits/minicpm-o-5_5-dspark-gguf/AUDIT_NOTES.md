# Static Security Audit — openbmb/MiniCPM-o-5_5-VL-only-DSpark-gguf

- **Repository:** https://huggingface.co/openbmb/MiniCPM-o-5_5-VL-only-DSpark-gguf
- **Audited revision:** a4dd53f667a98ae8c9ec6fde769479e00bc3dbd8
- **Audit date:** 2026-12-31 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Files:** Eleven GGUF draft files and a README.
- **Weights:** No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install scripts or bundled dependency manifests in the repository.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Caveat:** Benchmark and quality claims on the model card are the publisher's own.
- **Offline first run:** Download only the needed files, then launch with local files and HF_HUB_OFFLINE=1.
