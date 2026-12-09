# Audit: Steppe-H3-Video weights (TensorForger)
Date: 2026-12-09 (static, nothing run)
Source: https://huggingface.co/TensorForger/Steppe-H3-Video (created 2026-12-08 02:05 UTC, last modified 04:15 UTC)
Licence: MiniMax H3 Community License (LICENSE + NOTICE files).
Files: steppe_h3_video_259M_4step.safetensors, steppe_h3_video_259M_base.safetensors (bf16, 259M params), config.json (catalog), example workflow, README.
Formats: safetensors only. No pickle (.pt/.ckpt/.bin).
Example workflow nodes: comfy-core nodes plus SteppeLoadUpscaler / SteppeUpscaleLatent (from ComfyUI-Steppe, audited separately).
Verdict: clean (weights metadata only). Needs ComfyUI-Steppe >= 1.4.0, which phones home (see that audit).
