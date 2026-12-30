# Audit: Wan 2.1 ID-V2V (Eyeline Labs) with the ComfyUI template

- **Sources:** https://huggingface.co/Eyeline-Labs/ID-V2V (2026-07-15, Apache-2.0, SIGGRAPH Asia 2026 research release) | https://huggingface.co/Kijai/Wan_ID_V2V_comfy (INT8 ConvRot repack, 2026-07-29) | https://github.com/Comfy-Org/workflow_templates/blob/main/templates/video_wan_idv2v.json
- **What it is:** Wan 2.1 I2V 14B with VACE control. You edit the first frame of a clip (new scene, lighting, style); the output keeps the person's face, hair, gaze and motion from the source video.
- **Files:** upstream checkpoints are .pth pickle files (77.8 GB each) — **avoid these**. The ComfyUI template uses Kijai's safetensors INT8 ConvRot file (20.2 GB) plus standard Wan 2.1 files (umT5 FP8 text encoder, CLIP vision H, Wan 2.1 VAE, lightx2v step-distill LoRA), all safetensors.
- **Code:** none beyond ComfyUI core (already audited). The template only lists Hugging Face download links for manual download.
- **Licence:** Apache-2.0 (model); Wan 2.1 base Apache-2.0.
- **Verdict:** **clean (weights only, safetensors path)**. Rejected path: the original .pth checkpoints (pickle).
- Static audit only; files were listed, not loaded. Not a guarantee.
