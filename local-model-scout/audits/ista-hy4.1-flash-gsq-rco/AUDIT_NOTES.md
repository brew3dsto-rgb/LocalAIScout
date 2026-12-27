# Static Security Audit — ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF

- **Repository:** https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF
- **Audited revision:** d889a8ef40bc02a08db0719920607c095de81541
- **Audit date:** 2026-12-27
- **Licence:** Tencent Hy License 1.0
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Weights:** 9 GGUF files (four model builds, shared Engram table, vision projectors, draft models). No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, install scripts or dependency manifests.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Details:** Downloaded documentation, licence, chat template and tensor-allocation tables. The card states the embedded chat template is unchanged from the base model.
- **Offline first run:** Download only the needed GGUF files, then launch llama.cpp with local files and HF_HUB_OFFLINE=1.
