# Audit note: YiMu-VidGen/YiMu + YiMu-v1 LoRA (2026-12-31)

Quick static read only; no code was run.

- **Repo:** https://github.com/YiMu-VidGen/YiMu (Apache-2.0, organization repo created 2026-12-18). Weights: https://huggingface.co/YiMu-VidGen/YiMu-v1 (4.15 GB safetensors LoRA for MiniMax-H3 Ref2VA, MiniMax H3 Community License).
- **What it is:** a talking-avatar director: one picture plus a voice sample, then timed text instructions; generates speech and video together.
- **Network:** launcher sets `HF_HUB_OFFLINE=1`; loaders use `local_files_only=True`. No outbound calls seen in a quick scan.
- **Why not reported:** it runs the full BF16 H3 Ref2VA model (~143 GB of weights) in FastVideo with no CPU offload and defaults to 8 GPUs (`GPUS=8`). Exceeds every tier.
- **Verdict:** skipped (exceeds every tier); no full audit done.
