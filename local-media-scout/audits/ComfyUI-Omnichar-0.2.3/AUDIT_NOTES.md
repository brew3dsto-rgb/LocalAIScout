# Static Security Audit: omnichar/ComfyUI-Omnichar v0.2.3

- **Repo:** https://github.com/omnichar/ComfyUI-Omnichar
- **Reviewed commit:** `64acd23` (v0.2.3, 2026-12-21)
- **Repo age & author:** Repo created 2026-10-02 (148 stars); GitHub organization created 2026-06-15 (8 public repos).
- **Licence:** GPL-3.0 (node pack); Apache-2.0 (bundled `packages/omnichar-sdk`).
- **Dependencies:** `omnichar-sdk>=0.1.1,<0.2` (pinned upper bound in both `pyproject.toml` and `requirements.txt`). No `setup.py` or custom build hooks.
- **Static grep findings:**
  - Weights loading: `nodes/lora.py` uses `safetensors` byte loading directly (no pickle / `torch.load`).
  - Network calls: `packages/omnichar-sdk/src/omnichar_sdk/license.py` contacts `https://api.omnichar.org/v1/licenses/verify` and `https://api.omnichar.org/v1/licenses/usage` via `urllib.request` (HTTPS with no-redirect handler) when decoding DRM/licensed `.char` files. `nodes/licensing.py` also registers local ComfyUI `aiohttp` routes, and v0.2.2 added an optional Cloud character sheet feature on Decode.
  - Obfuscation / `eval` / `exec` / `subprocess`: None found in runtime code.
- **Verdict:** **clean but phones home** — Contacts `https://api.omnichar.org/v1` for license verification and usage reporting on licensed `.char` files (and offers an optional cloud character sheet path). Unlicensed local `.char` files work offline.
- **Note:** A static audit is not a guarantee. Use only local, unlicensed `.char` files and run ComfyUI offline with `unshare -rn` or `firejail --net=none`.
