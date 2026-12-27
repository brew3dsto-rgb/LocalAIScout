# Static Security Audit — theroyallab/tabbyAPI

- **Repository:** https://github.com/theroyallab/tabbyAPI
- **Audited commit:** 263a74089a418e02405573278d215287511dbe5d (2026-12-27 2:02 AM ET)
- **Licence:** AGPL-3.0
- **Method:** Read-only static inspection of a shallow git clone, plus the changes since e3fead4; no code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Network calls & telemetry:** common/image_util.py fetches remote images supplied in requests; common/downloader.py supports model downloads. No third-party analytics or crash-reporting SDK was found. The optional Colab example downloads cloudflared; it is not needed for local use.
- **Install hooks & dependencies:** start.sh creates a virtual environment and runs start.py, which installs dependencies on first run or with --update-deps; update scripts can also run git pull. Many Python dependencies in pyproject.toml are unpinned or only lower-bounded. Optional GPU extras reference prebuilt PyTorch and ExLlamaV3 wheels from download.pytorch.org and the ExLlamaV3 GitHub releases.
- **Recent changes:** The new /lora-adapters listing requires an API key; changing adapters requires the admin key. Adapters are discovered under the configured LoRA directory. No packaging or dependency changes were part of this window's diff.
- **Obfuscation & binaries:** No prebuilt native executables or pickle weights found in the git tree. Base64 use in first-party code handles image data and embeddings. Bundled web UI libraries are minified third-party JavaScript.
- **Offline first run:** Preinstall dependencies in a dedicated virtual environment, place EXL3 safetensors in the local model directory, keep API-key authentication enabled, and set HF_HUB_OFFLINE=1.
