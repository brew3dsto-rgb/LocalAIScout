# One-Off Test Note — 2026-12-20: `Kablex/ComfyUI-Ref2VA-VSA`

- **Hardware tier:** RTX 5070 Ti (16 GB Blackwell `sm_120`, NVFP4/FP8/INT8/BF16) + RTX 4070 Ti SUPER (16 GB Ada `sm_89`, FP8/INT8/BF16, no NVFP4) on an x1 riser, 64 GB DDR4, Linux, CUDA 12.8–13.x, no `sudo`.
- **Target repo:** https://github.com/Kablex/ComfyUI-Ref2VA-VSA
- **Pinned commit to test:** `323a0a5f7c636cc70f95464145732f81f04a72e9` (last pushed 2026-10-17; 1,118 stars; no tagged releases)
- **Audit verdict:** **clean** — static code audit recorded in [`local-media-scout/audits/ComfyUI-Ref2VA-VSA/AUDIT_NOTES.md`](../../../audits/ComfyUI-Ref2VA-VSA/AUDIT_NOTES.md). Code was read only and never executed; **a static audit is not a guarantee**.
- **Interface:** ComfyUI custom node (`Ref2VAVSAGatePatch` / `FastH3VSAPatch`)
- **Targets improved:** #1 MiniMax-H3 speed and detail; #4 Multi-clip character continuity (Ref2VA)
- **Licences:**
  - Node code: Apache-2.0
  - Gate weights (`fasth3_vsa_gate.safetensors`): `other` ([FastVideo licence](https://huggingface.co/FastVideo/FastVideo-FastH3-4-step-Preview-v1-LoRA/blob/main/LICENSE))
  - MiniMax-H3 base checkpoints: MiniMax H3 Community License (excludes US, EU, UK, South Korea)

---

## What It Does

`Ref2VAVSAGatePatch` transplants 50 learned `to_gate_compress` matrices from FastVideo's VSA-H3 checkpoint onto ComfyUI's native `MiniMaxH3Model` Ref2VA base and routes attention through `comfy-kitchen`'s CUDA `sol_attn` kernel. Text, reference image/video/audio, and target audio tokens stay 100% dense (exempt prefix), while generated-video key tiles are top-k pruned (default 50–75% sparsity). The README reports ~72 s warm (~95 s cold) and ~13.5 GB peak VRAM on an RTX 4090 for a 5 s 1344×768 4-step Ref2VA clip.

---

## Preflight Checks (Run Before Downloading Weights)

1. **Check PyTorch CUDA version and NVIDIA driver:**
   ```bash
   nvidia-smi --query-gpu=name,driver_version,memory.total --format=csv
   python -c "import torch; print('torch:', torch.__version__, 'cuda:', torch.version.cuda)"
   ```
2. **Check `comfy-kitchen` CUDA backend and `sol_attn` capability:**
   ```bash
   python -c "import comfy_kitchen as ck; print(ck.list_backends())"
   ```
   - **Known blocker ([issue #2](https://github.com/Kablex/ComfyUI-Ref2VA-VSA/issues/2)):** ComfyUI disables the `comfy-kitchen` CUDA backend when PyTorch is built against CUDA < 13.0 (and CUDA 13.0 wheels require NVIDIA driver 580+).
   - `nodes.py` hard-fails if `sol_attn` is unavailable or if attention inputs are not CUDA BF16 with `head_dim=128`.
   - If the `cuda` backend shows `disabled: True` or lacks `sol_attn`, stop and report the exact output rather than upgrading PyTorch in place without approval.

---

## Required Weights (All `.safetensors`, Manual Download)

- **Diffusion model** (`models/diffusion_models/`): [`minimax_h3_ref2va_pruned_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/MiniMax_H3_repackaged/resolve/main/split_files/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors)
- **VSA gate** (`models/loras/`): [`fasth3_vsa_gate.safetensors`](https://huggingface.co/barelymining/ComfyUI-MiniMax-H3-FastVideo/resolve/main/fasth3_vsa_gate.safetensors) (3.85 GB, 50 BF16 tensors; can also be extracted locally from a FastH3 VSA checkpoint with `tools/extract_vsa_gate.py`)
- **4-step Turbo LoRA** (`models/loras/`): [`minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors`](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors)
- **Text encoder** (`models/text_encoders/`): [`qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors`](https://huggingface.co/Comfy-Org/MiniMax_H3_repackaged/resolve/main/split_files/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) on the RTX 5070 Ti (`sm_120`); on the RTX 4070 Ti SUPER (`sm_89`), use a non-NVFP4 (INT8/FP8) Qwen3-VL text encoder variant instead.
- **VAEs** (`models/vae/`): [`minimax_h3_video_vae_fp16.safetensors`](https://huggingface.co/Comfy-Org/MiniMax_H3_repackaged/resolve/main/split_files/vae/minimax_h3_video_vae_fp16.safetensors) and [`minimax_h3_audio_vae_fp32.safetensors`](https://huggingface.co/Comfy-Org/MiniMax_H3_repackaged/resolve/main/split_files/vae/minimax_h3_audio_vae_fp32.safetensors)

---

## Offline First-Run Setup

1. Clone into `ComfyUI/custom_nodes/` and verify the exact audited commit:
   ```bash
   git clone https://github.com/Kablex/ComfyUI-Ref2VA-VSA
   cd ComfyUI-Ref2VA-VSA && git checkout 323a0a5f7c636cc70f95464145732f81f04a72e9
   ```
2. Place all `.safetensors` files locally before starting ComfyUI.
3. Launch ComfyUI with networking disabled (no `sudo` needed):
   ```bash
   unshare -rn python main.py
   # or:
   firejail --net=none python main.py
   ```

---

## Test Plan & Metrics to Record

Run on **one 16 GB card at a time** (start on RTX 5070 Ti `sm_120`; optionally repeat on RTX 4070 Ti SUPER `sm_89`):

1. **Dense 4-step baseline:** Load `workflows/ref2va_vsa_4step_api.json` (or `workflows/ref2va_vsa_4step_rtx4090.json`) with `Ref2VAVSAGatePatch` bypassed. Fix seed, prompt, and reference image. Start at a moderate resolution (e.g., 832×480 or 960×544) to confirm fit on 16 GB, then test 1344×768 / 124 frames if VRAM allows.
2. **VSA sweep (same seed/prompt/reference):** Re-enable `Ref2VAVSAGatePatch` with `fasth3_vsa_gate.safetensors` and test `sparsity=0.50`, `0.70`, and `0.75`.
3. **Watch the 16 GB ceiling:** The README lists 24 GB VRAM as a requirement even though peak VRAM on a 4090 was ~13.5 GB. Specifically check whether the 3.85 GB BF16 gate triggers OOM or heavy CPU offload/block-swap into the 64 GB DDR4 pool.
4. **Record:**
   - Preflight output (driver, PyTorch CUDA, `comfy_kitchen` backend status)
   - Cold and warm wall-clock render time (dense vs VSA at 0.50 / 0.70 / 0.75)
   - Peak VRAM and peak system RAM per run
   - Visual/audio quality and character-identity fidelity vs dense on the same seed
   - Pass/fail verdict and whether it offers a real speedup over existing `tela` / ComfyUI Ref2VA runs on 16 GB
