# Audit: ComfyUI-Steppe 1.4.1 (TensorForger)
Date: 2026-12-09 (static, nothing run). Commit 42e290d (2026-12-08).
Repo: https://github.com/TensorForger/ComfyUI-Steppe  created 2026-11-21, 212 stars, 13 commits, MIT.
Author: TensorForger, GitHub account since 2026-04, 11 public repos (VaeZip, FluxRT, comfyui-flow-upscaler...). Young but active in the latent-upscaler niche.
Release binaries: none (pure Python, no CI (automated build) workflows). Comfy registry publisher id tensorforger.
Install hooks: pyproject uses plain setuptools; no cmdclass, no install.py, no prestartup script, no postinstall.
Dependencies: safetensors>=0.4, huggingface_hub>=0.23 (lower-bound pinned, real packages, no typosquats). torch optional.
Network:
- steppe/catalog.py download_model(): hf_hub_download of a released model from its HF (Hugging Face) repo when the selected file is missing from models/latent_upscale_models (first-use auto-download; the node tooltip says so).
- steppe/catalog.py fetch_repository_catalog()/report_updates(): every time a released model is loaded, it fetches config.json from the HF repo (etag_timeout=5) to log a "newer version available" warning. Fails silently offline.
- steppe/model.py released_model_path(): same hf_hub_download fallback for the Python API.
Only host contacted: huggingface.co (TensorForger/Steppe-* repos). No telemetry, analytics, IPs, or other URLs.
eval/exec/base64/subprocess: none (only torch module .eval()). No torch.load / pickle; weights via safetensors.
Verdict: clean but phones home (huggingface.co: model auto-download on first use + version-check of config.json on each load). Put the weights in place manually and run with HF_HUB_OFFLINE=1 or no network to stop both.
