# Audit: OrientLuna/MiniMini-H3-Realita-4-bit (2026-12-21)

Static metadata/file-list audit on an isolated box (weights not loaded). **A static audit is not a guarantee.**

- **Source:** https://huggingface.co/OrientLuna/MiniMini-H3-Realita-4-bit (created 2026-12-19 9:12 PM ET, updated 2026-12-20 9:58 AM ET; 20 downloads). X: https://x.com/NO8D_2026/status/2134809840639729686
- **Licence:** MiniMax H3 Community License Agreement
- **Files:** `minimini-h3-realita-w4a8-ldlq.safetensors` (12.54 GB, 11.68 GiB), `LICENSE`, `NOTICE`, `README.md`, `README_zh.md`, demo MP4, two workflow JSON files. No Python code, no pickle files.
- **Workflow check:** both bundled workflows contain `OrbitX2VLoadH3UNET`, so they need the ComfyUI-OrbitX2V node pack even though the README says the file loads in stock ComfyUI. The stock `UNETLoader` route is untested here.

## Verdict: clean (weights only)
Pre-place the `.safetensors` file locally and run offline (`unshare -rn` or `firejail --net=none`).
