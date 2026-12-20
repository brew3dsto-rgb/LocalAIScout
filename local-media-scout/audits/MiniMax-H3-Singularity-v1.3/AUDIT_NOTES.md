# sfumato-ai/MiniMax-H3-Singularity v1.3 (INT4 W4A8 + NVFP4): weights metadata check 2026-12-17

- Weights: https://huggingface.co/sfumato-ai/MiniMax-H3-Singularity (created 2026-12-15 8:06 PM ET, last modified 2026-12-15 10:34 PM ET). Licence: MiniMax H3 community licence (licence "other", LICENSE + NOTICE files included).
- Base: community Ref2VA fine-tune WarmBloodAban/Minimax-h3_Singularity v1.3, requantized by the tela authors with Hessian calibration.
- Files: v1.3/minimax-h3-singularity-v1.3-ref2va-int4.safetensors (11.77 GB, W4A8 = 4-bit weights, 8-bit activations), v1.3/minimax-h3-singularity-v1.3-ref2va-nvfp4.safetensors (12.83 GB, Blackwell sm_120), a small act-scales safetensors file. All safetensors, no pickle, no code.
- Model card: 17.02 GiB peak VRAM for the INT4 Ref2VA example on an RTX 4090 (24 GB); 16 GB cards depend on tela's block streaming/offload.
- Method: file list and model card read only; weights were not downloaded or loaded.

## Verdict: clean (weights metadata only; safetensors). A static check is not a guarantee.
