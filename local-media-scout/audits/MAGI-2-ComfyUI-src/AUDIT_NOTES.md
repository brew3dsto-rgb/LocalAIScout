# Audit: alisson-anjos/MAGI-2-ComfyUI (2026-12-29)

Static read only; no code was run. A static audit is not a guarantee.

- **Repo:** https://github.com/alisson-anjos/MAGI-2-ComfyUI, HEAD 7ffebb5 (2026-12-29 7:52 AM ET). Created 2026-12-28, 59 commits in one day, so it is changing fast. Author account from 2022 with 51 public repos and other audited H3 work.
- **Weights:** https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI (quantized MAGI-2 482B mixture-of-experts audio-video model: ternary ~113 GB, QTIP 2-bit ~128 GB, LF 2-bit ~137-155 GB, W4A8 ~256 GB on disk), safetensors.
- **Licence:** MAGI Model Community License v1.0 (non-commercial only without a separate commercial licence; GitHub shows NOASSERTION).
- **Releases:** one release with sample videos/images only; no binaries.
- **Dependencies:** comfy-kitchen, transformers, diffusers, einops, imageio[ffmpeg], soundfile, pydantic, safetensors, Pillow, huggingface-hub (minimum versions, not pinned; all well-known names).
- **Network:** only `download_models.py`, a script you run yourself, which pulls from Hugging Face repos Alissonerdx/MAGI-2-ComfyUI, Qwen/Qwen3.5-27B, sand-ai/MAGI-2-TurboVAED, earlab/EAR_VAE and Wan-AI/Wan2.2-TI2V-5B (has `--dry-run`). Node code loads tokenizers with `local_files_only=True`; no automatic downloads, no telemetry.
- **Native code:** `ctypes` calls to libc `mmap`/`madvise` and CUDA `cudaHostRegister` for pinned-memory streaming of weights from disk (O_DIRECT). No bundled binaries.
- **Install hooks / obfuscation:** none; no eval/exec; base64 not used.
- **Pickle:** `Wan2.2_VAE.pth` (official Wan-AI file, image-to-video only) is loaded with `torch.load` without an explicit `weights_only`; on PyTorch 2.6 or newer that defaults to the safe weights-only mode. Use PyTorch 2.6+ (CUDA 12.8 builds already are).
- **Verdict:** **clean**.
