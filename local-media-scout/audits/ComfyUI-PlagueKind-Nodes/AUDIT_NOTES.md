# Audit: ComfyUI-PlagueKind-Nodes

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/PlagueKind/ComfyUI-PlagueKind-Nodes
- **version**: v1.6.10 (f30339e, 2026-11-30); bundles H3 Video Upsampler 0.7.5 (2026-11-28)
- **verdict**: clean
- **licence**: MIT
- **age**: created 2026-05-13, 105 commits, 8 authors
- **ci**: no binaries; registry publish workflow only
- **notes**: Network: none at runtime (aiohttp imports are ComfyUI local routes for the LoRA (low-rank adaptation)/RefMod loaders). Face pass uses OpenCV YuNet ONNX (Open Neural Network Exchange format) face detector (232 KB, MIT) shipped in repo models/ and SHA-256 checked; no auto-download. Upscaler loads minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors from models/latent_upscale_models (safetensors). One torch.load with weights_only=True in video_upsampler.py (legacy path). No eval/exec, no obfuscation, no install hooks. New: face_pass auto/on/off (small-face re-draw per tracked face), low-VRAM chunking, ref bias (v1.6.8), aug tokens (v1.6.7).

Raw grep output: .scan_raw.txt (from ../scan.sh)
