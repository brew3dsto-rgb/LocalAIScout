# Audit: PedroMarinhoDev/ComfyUI-ReCaVSR (2026-12-29)

Static read only; no code was run. A static audit is not a guarantee.

- **Repo:** https://github.com/PedroMarinhoDev/ComfyUI-ReCaVSR, HEAD 8317694 (2026-11-10). Created 2026-11-10, 3 commits. Author account created 2026-09 (12 public repos), so short history.
- **Upstream:** https://github.com/kopperx/ReCaVSR (Apache-2.0, created 2026-09-13, 18 commits) and weights at https://huggingface.co/kopper/ReCaVSR (Apache-2.0). Converted INT8 transformer at https://huggingface.co/PedroMarinhoDev/ReCaVSR-ComfyUI.
- **Licence:** GPL-3.0 (node code; Apache-2.0 parts noted in LICENSE-APACHE/NOTICE).
- **Releases:** none; no binaries.
- **Dependencies:** `triton`, `opencv-python-headless` (unpinned, well-known names).
- **Network:** none in node code. Missing model files raise an error telling the user to download them; nothing is fetched automatically. Upstream repo network references are demo-video links in its docs web page only.
- **Install hooks / obfuscation:** none; no setup.py, no eval/exec/base64.
- **Weights:** safetensors only (transformer 10.6 GB BF16 or 6.27 GB INT8 ConvRot, VAE 2.82 GB, flash decoder 0.23 GB). No torch.load.
- **Verdict:** **clean**.
