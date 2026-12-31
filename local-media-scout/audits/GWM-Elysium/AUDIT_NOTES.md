# Audit note: OpenGWM/GWM-Elysium + GWM-Elysium-v1 LoRA (2026-12-31)

Not run; files listed and README read only.

- **Repo:** https://github.com/OpenGWM/GWM-Elysium (organization repo created 2026-12-11). Weights: https://huggingface.co/OpenGWM/GWM-Elysium-v1 (16.6 GB four-step LoRA for MiniMax-H3 Ref2VA, safetensors; MiniMax H3 Community License).
- **What it is:** interactive "world model" streaming on H3 Ref2VA: redirect or edit a clip while it renders.
- **Why not reported:** needs the full BF16 H3 Ref2VA base (144 GB) plus the 16.6 GB LoRA; deployment profiles start at one H200 (141 GB). Exceeds every tier.
- **Verdict:** skipped (exceeds every tier); no full audit done.
