# Static Security Audit — ikawrakow/ik_llama.cpp

- **Repository:** https://github.com/ikawrakow/ik_llama.cpp
- **Audited commit:** 8de58eeb9f1035e31de78c27abc49a0dc1fb0ad9 (2026-12-27 6:58 AM ET)
- **Licence:** MIT
- **Method:** Read-only static inspection of a shallow git clone, focused on the 23 files changed since 34eb4f6, plus repository-wide pattern scans and packaging files; no code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Network calls & telemetry:** The engine can download models from Hugging Face when given a remote model reference. No third-party analytics SDK was found. The recent server change reduces logging of prompt data at normal verbosity.
- **Install hooks & dependencies:** Builds with CMake. Python conversion dependencies use version ranges rather than exact pins and are not needed to run existing GGUF files. Some optional CMake components can fetch external projects (for example llguidance and TLS libraries in vendored cpp-httplib). No packaging changes in this window's diff.
- **Obfuscation & binaries:** No prebuilt native executables or pickle files were found in the git tree. Long encoded-looking lines are in bundled minified web UI assets.
- **Recent changes:** Added lines in the window's diff showed no new network calls, subprocesses, dynamic execution or telemetry.
- **Offline first run:** Build from source with CUDA enabled and load local GGUF files.
