# Static Security Audit: Comfy-Org/ComfyUI PR #18626 (ForecastCache)

- **Repo:** https://github.com/Comfy-Org/ComfyUI
- **PR / Commit:** https://github.com/Comfy-Org/ComfyUI/pull/18626 (commit `dd235f0`, merged 2026-12-22)
- **Licence:** GNU General Public License v3.0 (GPL-3.0)
- **Files changed:** `comfy_extras/nodes_easycache.py` (+219 / -0 lines)
- **Static grep findings:**
  - Network calls: None.
  - Install hooks / dependencies: None.
  - Obfuscation / `eval` / `exec` / `subprocess` / `base64`: None.
  - Weights / pickle: None (pure PyTorch tensor caching/forecasting wrapper around `DIFFUSION_MODEL`).
- **Verdict:** **clean**
- **Note:** A static audit is not a guarantee. Run ComfyUI offline first with `unshare -rn` or `firejail --net=none`.
