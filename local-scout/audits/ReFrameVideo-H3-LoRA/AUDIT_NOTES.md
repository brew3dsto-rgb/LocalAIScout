# Audit: ReFrameVideo H3 LoRA (low-rank adaptation; weights only)

Checked 2026-12-08 (Hugging Face metadata and README only; nothing downloaded or run).

- **url**: https://huggingface.co/VoidEclipseAI/MiniMax-H3-ReFrame-VideoInpainting-LoRA (via @SD_Tutorial https://x.com/SD_Tutorial/status/2130207325529202764)
- **version**: ReFrameVideo-H3-LoRA-v1.safetensors (0.6 GB); HF (Hugging Face) repo created 2026-11-18, last modified 2026-11-26
- **verdict**: clean (weights metadata only)
- **licence**: MiniMax H3 Community License Agreement
- **format**: .safetensors only (no pickle). Recommended base: minimax_h3_ref2va_int8_convrot.safetensors.
- **what it does**: Ref2VA (reference-to-video-and-audio) LoRA that treats flat grey (RGB 128) areas + a redraw mask as "empty, fill me", turning a rough cut (subjects moved, holes grey) into a finished clip. Optional clean first-frame ref stabilises the background.
- **not audited**: the companion editor https://github.com/VoidEclipseAI/ReFrameVideo (AGPL-3.0, created 2026-11-18).
