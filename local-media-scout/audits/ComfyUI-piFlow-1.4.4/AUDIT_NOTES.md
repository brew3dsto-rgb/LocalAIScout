# Static Security Audit: Lakonik/ComfyUI-piFlow v1.4.4

- **Repo:** https://github.com/Lakonik/ComfyUI-piFlow
- **Reviewed commit:** `d36494a` (v1.4.4, 2026-12-21; includes `c75ab5d` built-in Spark-Attn workflows and `faeb857` scalar conditioning weight fix)
- **Repo age & author:** Created 2025-11-07 (602 stars); author account active since 2019 (17 public repos, 320 followers).
- **Licence:** Apache-2.0
- **Release binaries:** Pure Python/PyTorch custom node pack (no compiled release binaries).
- **Dependencies / install hooks:** `pyproject.toml` lists ComfyUI Registry metadata (`requires-comfyui = ">=0.45.0"`), no `setup.py`, no post-install hooks, no third-party pip requirements.
- **Static grep findings:**
  - Network calls: None in Python source (only URLs are repository/icon metadata in `pyproject.toml` and licence text in `LICENSE`).
  - Obfuscation / `eval` / `exec` / `subprocess` / `base64`: None.
  - Hidden auto-downloads / pickle weights: None.
- **Verdict:** **clean**
- **Note:** A static audit is not a guarantee. Start ComfyUI offline first with `unshare -rn` or `firejail --net=none`.
