# Audit: Tencent-Hunyuan/MovieRoll v0.2.0 (2026-12-31)

Static read only; no code was run. A static audit is not a guarantee.

- **Repo:** https://github.com/Tencent-Hunyuan/MovieRoll, HEAD 993e5d3 (2026-12-18 ET). Created 2026-11-11 under the Tencent-Hunyuan organization; about 1,250 stars; 35 commits from 4 contributors (research team, Peking University / Tencent Hunyuan / HKUST). Main author account created 2023 with 36 public repos.
- **Releases:** v0.1.0 and v0.2.0 tags (2026-12-19 ET), source only, no binaries.
- **Weights:** https://huggingface.co/yunyangge/MovieRoll (also on ModelScope). All .safetensors: base 33.3 GB BF16, distilled T2V / I2V 33.3 GB BF16 each, distilled T2V / I2V INT8 (W8A8 + AdaLN-128) 6.1 GB each. Shared parts come from upstream: HunyuanVideo-1.5 VAE, Qwen2.5-VL-7B-Instruct text encoder, byt5-small, Glyph-SDXL-v2 (its .pt checkpoint is loaded with `torch.load(weights_only=True)`, the safe mode).
- **Licence:** Tencent Hunyuan Community License (territory limits apply; read LICENSE before use).
- **What it is:** a long-video generator built on HunyuanVideo-1.5: rolling window denoising with a hierarchical KV (attention key/value) cache, plus a 5-step distilled model. One-minute 864×480 @ 24 fps clips (1,441 frames) from text or a first picture.
- **Network:** none in the inference path. `socket` is used only to pick a free localhost port for the single-process distributed setup. `wandb` (experiment logging) is imported only in training, only when a `wandb_project` is set in a training config. Models load from local folders you download yourself (`hf download` / `modelscope download` are manual steps in the README).
- **Install hooks:** plain setuptools `pyproject.toml`, no custom build hooks; no setup.py tricks. Optional CUDA extensions (FlashAttention-2, SageAttention at a pinned commit, SpargeAttn) are built from source by the user.
- **Dependencies:** mostly pinned (diffusers 0.35.0, transformers 4.57.1, huggingface_hub 0.34.0); `torch>=2.10`, `modelscope`, `psutil` unpinned but well-known names. No typosquats seen.
- **Obfuscation / exec:** none. `subprocess` only runs ffmpeg for MP4 writing. Training code uses `torch.load(weights_only=False)` on its own checkpoint files; not used for inference.
- **Hardware notes from code:** INT8 GEMM via a Triton kernel with fallback to `torch._int_mm` (works on sm_86 and newer); FP8 VAE convolution mode is used only on sm_89 and newer, older cards fall back to FP16. `--vram-mode auto|8gb|12gb|16gb|24gb|32gb` picks offload presets.
- **Agent folder:** markdown prompt-rewrite skills and a local JSON validator script; no network code.
- **Verdict:** **clean**.
