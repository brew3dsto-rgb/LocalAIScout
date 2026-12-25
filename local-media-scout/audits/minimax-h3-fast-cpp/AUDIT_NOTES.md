# Static Security Audit: Lomchat/minimax-h3-fast-cpp (HEAD 69de6ce)

- **Audited:** 2026-12-25
- **Repository:** https://github.com/Lomchat/minimax-h3-fast-cpp (commit `69de6ce`)
- **Repo age & author history:** Created 2026-12-25; user `Lomchat` (created 2021-10-10, 21 public repos).
- **Licence:** MIT (`LICENSE` present).
- **Release binaries / CI:** Source-only repository (C++/CUDA patches, Python utilities, optional demo scripts); no prebuilt binaries and no GitHub Actions workflows.
- **Install hooks & dependencies:** No `setup.py` or `install.py`. Core C++/CUDA patches apply to `stable-diffusion.cpp` and `ggml`. `scripts/merge_pih3_convrot.py` uses `torch` and `safetensors` (plus optional `huggingface_hub`).
- **Network calls & telemetry:**
  - Core patches (`patches/`) contain zero network calls.
  - `scripts/merge_pih3_convrot.py` runs 100% offline when passed local `--base-path` and `--adapter-path` arguments, but imports `huggingface_hub` (`hf_hub_download`, `snapshot_download`) to contact `huggingface.co` if repo IDs (`--base-repo` / `--adapter-repo`) are passed instead.
  - Optional `modal_worker/` and `web/` directories target cloud Modal deployment and are not needed for local use.
- **Execution / obfuscation:** No obfuscated code or hidden installers.
- **Weights format:** `.safetensors` only in `merge_pih3_convrot.py`.
- **Verdict:** **clean but phones home (optional)** — contacts `huggingface.co` only if repo IDs are passed to `merge_pih3_convrot.py` instead of local paths; optional `modal_worker/` is cloud-only and can be ignored.
- **Note:** A static audit is not a guarantee. Start offline first with `firejail --net=none` or `unshare -rn`.
