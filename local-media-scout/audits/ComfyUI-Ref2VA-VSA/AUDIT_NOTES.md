# Static Security Audit — `Kablex/ComfyUI-Ref2VA-VSA`

- **Repository:** https://github.com/Kablex/ComfyUI-Ref2VA-VSA
- **Audited commit:** `323a0a5f7c636cc70f95464145732f81f04a72e9` (2026-10-17T04:15:23Z)
- **Repo age / author:** Created 2026-09-05 (1,118 stars, no tagged releases, no `.github` workflows). Author `Kablex` account created 2013-03-13 (10 public repos).
- **Licence:** Apache-2.0 (`LICENSE`, `pyproject.toml`). External gate weights (`barelymining/ComfyUI-MiniMax-H3-FastVideo/fasth3_vsa_gate.safetensors`) list `license: other` linking to the FastVideo licence; MiniMax-H3 base checkpoints use the MiniMax H3 Community License (excludes US, EU, UK, South Korea).
- **Verdict:** **clean** (static code read only on an isolated box, never executed — a static audit is not a guarantee).

## Findings
- **Files:** `__init__.py`, `nodes.py`, `tools/extract_vsa_gate.py`, `pyproject.toml`, `requirements.txt`, `LICENSE`, `README.md`, 3 workflow JSONs, and static example media under `assets/`.
- **Dependencies:** `torch>=2.4.0`, `safetensors>=0.4.3`. No `setup.py`, post-install hooks, or `pip` invocations.
- **Network / telemetry:** Zero network calls (`requests`, `urllib`, `httpx`, `socket`, `curl`, `wget`, `hf_hub`, `snapshot_download`). No hidden auto-downloads; README provides manual download links only.
- **Execution / obfuscation:** Zero `subprocess`, `os.system`, `eval()`, `exec()`, `base64`, or `marshal`. Only `__import__("comfy.patcher_extension", fromlist=["WrappersMP"])` for ComfyUI's diffusion wrapper enum and `gate.eval()` (PyTorch inference mode).
- **Weights / deserialization:** `nodes.py` loads the gate file via `comfy.utils.load_torch_file(gate_path, safe_load=True)`. `tools/extract_vsa_gate.py` uses `safetensors.safe_open` and `safetensors.torch.save_file`. Remote header inspection of `fasth3_vsa_gate.safetensors` (3,853,522,616 bytes) confirmed 50 BF16 tensors (`blocks.{0..49}.attn.to_gate_compress.weight`, shape `[7168, 5376]`), no embedded metadata, and no pickle files.
