# Static Security Audit — oracomputing/Muse-Glimmer-1.5-30B-Ora-1.9bpw-OR

- **Repository:** https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-1.9bpw-OR
- **Audited revision:** 8131e6afa60f6443c59df9e5362cd31376ba7498
- **Audit date:** 2026-12-31 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Files:** Two safetensors checkpoints: the root checkpoint for ora-vllm (6.61 GB) and an EXL3 checkpoint in exllamav3/ (6.94 GB). No auto_map in either config.
- **Weights:** No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install scripts or bundled dependency manifests in the repository.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Caveat:** Benchmark and quality claims on the model card are the publisher's own.
- **Offline first run:** Download only the needed files, then launch with local files and HF_HUB_OFFLINE=1.
