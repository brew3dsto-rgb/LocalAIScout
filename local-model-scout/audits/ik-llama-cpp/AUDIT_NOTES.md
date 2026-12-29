# Static Security Audit — ikawrakow/ik_llama.cpp

- **Repository:** https://github.com/ikawrakow/ik_llama.cpp
- **Audited commit:** ba48d932f3d0f52d773b8d955d2d2319a6e7aef7 (2026-12-29 7:36 AM ET)
- **Licence:** MIT
- **Method:** Read-only static inspection of a shallow git clone, focused on the 28 files changed since 4502d8e, plus packaging files and a repository file listing; no code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Network calls & telemetry:** The engine can download models from Hugging Face when given a remote model reference. Server changes now require the API key for `/health?include_slots` and stop logging request bodies or exception texts at normal verbosity.
- **Install hooks & dependencies:** Builds with CMake. Python conversion dependencies use version ranges rather than exact pins and are not needed to run existing GGUF files. Some optional CMake components can fetch external projects. No packaging changes in this window's diff.
- **Obfuscation & binaries:** The tracked binary data files are vocabulary GGUFs under `models/`; no prebuilt native executables or pickle files were found in the git tree. The recent diff showed no added network calls, subprocesses, dynamic execution or telemetry.
- **Recent changes:** Added GGUF loader checks and rejection of invalid token IDs (#3387).
- **Offline first run:** Build from source with CUDA enabled and load local GGUF files.
