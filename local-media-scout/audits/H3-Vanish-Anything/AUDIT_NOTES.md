# Audit: subash/H3-Vanish-Anything (2026-12-29)

Static read only; no code was run. A static audit is not a guarantee.

- **Source:** https://huggingface.co/subash/H3-Vanish-Anything (uploaded 2026-12-27).
- **Contents:** `h3_vanish_anything.safetensors` (0.62 GB LoRA for MiniMax-H3 Ref2VA), a ComfyUI workflow JSON, README, licence and footage credits. No code.
- **Licence:** MiniMax H3 Community License (gated acceptance on Hugging Face; note its territory exclusions and use policy).
- **Workflow nodes:** ComfyUI core nodes (UNETLoader, LoraLoaderModelOnly, MiniMaxH3ReferenceToVideo, MiniMaxH3AddGuide, SamplerCustomAdvanced and others) plus VideoHelperSuite's Video Combine. No unknown custom nodes, no URLs that run code.
- **Weights:** safetensors only.
- **Verdict:** **clean (weights only)**.
