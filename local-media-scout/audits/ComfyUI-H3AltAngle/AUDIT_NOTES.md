# Static Security Audit: CCpt5/ComfyUI-H3AltAngle (v1.0.0)

- **Audited:** 2026-12-25
- **Repository:** https://github.com/CCpt5/ComfyUI-H3AltAngle (commit `874e803`, v1.0.0)
- **Repo age & author history:** Created 2026-12-24; user `CCpt5` (created 2018-04-01, 14 public repos).
- **Licence:** MIT (`LICENSE` present).
- **Release binaries / CI:** Source-only repository; no prebuilt binaries and no GitHub Actions workflows. Includes local unit tests (`tests/test_alt_angle_pack.py`).
- **Install hooks & dependencies:** No `setup.py` or `install.py`. `pyproject.toml` declares `dependencies = []`.
- **Network calls & telemetry:** None. `h3_alt_angle_nodes.py` imports only `math` from stdlib; zero network calls, URL fetches, or auto-downloads.
- **Execution / obfuscation:** None. No `eval`, `exec`, `subprocess`, `os.system`, or obfuscated code.
- **Weights format:** No weights downloaded or loaded; operates purely on ComfyUI image/latent/prompt tensors with stock MiniMax-H3 sampling.
- **Verdict:** **clean**
- **Note:** A static audit is not a guarantee. Start offline first with `firejail --net=none` or `unshare -rn`.
