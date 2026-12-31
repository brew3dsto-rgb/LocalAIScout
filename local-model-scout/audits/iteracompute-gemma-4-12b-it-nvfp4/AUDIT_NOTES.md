# Static Security Audit — IteraCompute/gemma-4-12B-it-NVFP4

- **Repository:** https://huggingface.co/IteraCompute/gemma-4-12B-it-NVFP4
- **Audited revision:** 023740c19596a3338d10f5f6a40945a41bcbd9a1
- **Audit date:** 2026-12-31 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Files:** Two compressed-tensors NVFP4 safetensors shards (8.25 GB combined), configuration files, a chat template and tokenizer files. No auto_map in the config. The card suggests an unpinned pip upgrade; pin versions in a separate environment instead.
- **Weights:** No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install scripts or bundled dependency manifests in the repository.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Caveat:** Benchmark and quality claims on the model card are the publisher's own.
- **Offline first run:** Download only the needed files, then launch with local files and HF_HUB_OFFLINE=1.
