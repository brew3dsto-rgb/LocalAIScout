# Static Security Audit — `zgsndzq/qwen4-35b-flash2`

- **Repository:** https://github.com/zgsndzq/qwen4-35b-flash2
- **Paired Hugging Face weights:** https://huggingface.co/SuperLogic/Qwen4-35B-A3B-abliterated-Dflash2-GGUF
- **Audited commit:** `10835f542fa78c44e257d6e37a382576dca6a603` (2026-12-26; release `v1.0.0`)
- **Licence:** `MIT + NO CLAUDE License (MITNC-1.0)` (fork/derivative of Strata; paired GGUF weights tagged Apache 2.0)
- **Method:** Read-only static inspection of shallow git clone on the box; no code, build step, or install script was executed. Cloned source was deleted immediately after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Network calls & telemetry:**
  - Local server/dashboard metrics (`--batch-telemetry`) are disabled unless enabled via flag and bind to loopback (`127.0.0.1`).
  - Model-source manifests (`terminal/data/qwen4-sources.json`, `terminal/data/nemochonk-sources.json`) list Hugging Face and `modelscope.cn` / `modelscope.ai` URLs for optional weight downloads; `--offline` mode is supported.
  - No third-party analytics or crash-reporting SDKs (Sentry, PostHog, Mixpanel, Google Analytics) were found.
- **Install hooks & packaging:**
  - Includes `tools/packaging/install.sh`, `tools/packaging/install.ps1`, `terminal/setup.py`, and CMake files (`engine/CMakeLists.txt`).
  - GitHub Release `v1.0.0` attaches a prebuilt Windows zip (`qwen4-35b-flash2-win64-v1.0.0.zip`). On Linux, build the C++ engine from source with CMake and install `terminal/requirements.txt` inside a dedicated virtual environment rather than running opaque install scripts or trusting prebuilt archives.
- **Obfuscation, dynamic execution, & binaries:**
  - Zero prebuilt executables (`.exe`, `.dll`, `.so`, `.dylib`) or pickle files (`.pt`, `.pkl`) in the git tree.
  - `base64.b64decode` occurs only in `terminal/serve/server.py` (image data-URI decoding) and `terminal/serve/responses.py` (Responses API reasoning payload round-tripping).
  - `subprocess.Popen` is used in `terminal/strata_cli/` and `terminal/serve/` to spawn local engine and server child processes.
- **Offline first-run tip:** Download the GGUF and DFlash2 pack files separately, build from source, and launch with `--offline`.
