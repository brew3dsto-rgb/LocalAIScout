# Audit: onevfall/CineLong (code) + onevfall/CineLong LoRA (2026-12-31)

Static read only; no code was run. A static audit is not a guarantee.

- **Repo:** https://github.com/onevfall/CineLong, HEAD 29fa277 (2026-12-31 1:17 AM ET). Created 2026-12-30; 2 commits; new research account. ICLR 2027 paper code.
- **Weights:** https://huggingface.co/onevfall/CineLong (created 2026-12-30): `cinelong_full_lora.safetensors` only (1.19 GB, BF16, rank 128). No pickle.
- **Licence:** code Apache-2.0 with a scope note; LoRA under the MiniMax H3 Community License (territory limits).
- **What it is:** multi-minute, multi-shot MiniMax-H3 FL2VA (first-and-last-frame-to-video-and-audio) generation with keyframe long-term memory and a short audio/video tail from the previous chunk, for character and scene continuity across clips. Runs on DiffSynth-Studio, not ComfyUI.
- **Network:**
  - The default history router (`--router-backend openai_api`) sends prompts and keyframe images (base64) to an OpenAI-compatible endpoint, default `https://api.openai.com/v1`, model gemini-3.1-pro-preview. A local option exists (`local_vlm`, a local Qwen-VL server or model; that loader uses `trust_remote_code=True`), and the no-API demo uses `--memory-selection recent`.
  - DiffSynth model loading downloads base weights from ModelScope (or Hugging Face) by model id unless `--base-model-dir` points at local files. CLIP-L is loaded by Hugging Face id.
  - Optional local HPSv3 scoring server (localhost only).
- **Install hooks:** none (no setup.py / pyproject). Requirements unpinned but well-known names.
- **Exec / pickle:** `torch.load` on its own cached audio files, with a fallback to the unsafe mode if the safe mode fails; `subprocess` runs ffmpeg only.
- **Verdict:** **clean but phones home** (hosted router by default, model downloads by id).
- **Tier fit:** none today. The pipeline runs the BF16 H3 FL2VA model through DiffSynth with CPU offload: about 66 GB transformer + 67 GB text encoder + 10 GB VAE (~143 GB), beyond every tier's VRAM + RAM. Not reported; revisit if a ComfyUI or quantized (FP8/INT8) path appears.
