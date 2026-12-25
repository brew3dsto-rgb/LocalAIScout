# Static Security Audit: dheeai/ComfyUI-H3-CrispVAE (v0.3.0) + indhic-ai/MiniMax-H3-CrispVAE

- **Audited:** 2026-12-25
- **Repository:** https://github.com/dheeai/ComfyUI-H3-CrispVAE (commit `d5081ea`, v0.3.0)
- **Weights:** https://huggingface.co/indhic-ai/MiniMax-H3-CrispVAE
- **Repo age & author history:** Created 2026-12-23; organization `dheeai` (created 2014-09-23, 35 public repos).
- **Licence:** GPL-3.0 (ComfyUI node pack); MiniMax-H3 Community License Agreement (weights).
- **Release binaries / CI:** Source-only repository; no prebuilt binaries and no GitHub Actions workflows.
- **Install hooks & dependencies:** No `setup.py` or `install.py`. `pyproject.toml` lists only `["torch", "safetensors"]`.
- **Network calls & telemetry:** None. Static grep across `__init__.py`, `nodes.py`, `crispvae.py`, and `comfy_fast.py` found zero HTTP clients, sockets, URL fetches, or auto-download calls.
- **Execution / obfuscation:** None. No `eval`, `exec`, `subprocess`, `os.system`, or base64-encoded payloads.
- **Weights format:** `.safetensors` only (`minimax_h3_crispvae_enc_int8_convrot.safetensors` 2.23 GiB, `enc_bf16` 3.73 GiB, decoder-only 1.56 / 3.05 GiB). Uses `safetensors.safe_open` and `comfy.utils.load_torch_file`.
- **Verdict:** **clean**
- **Note:** A static audit is not a guarantee. Start offline first with `firejail --net=none` or `unshare -rn`.
