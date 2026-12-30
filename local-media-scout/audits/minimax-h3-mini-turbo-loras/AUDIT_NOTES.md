# Audit: PotatoForge/minimax-h3-mini-turbo-loras

- **Source:** https://huggingface.co/PotatoForge/minimax-h3-mini-turbo-loras (created 2026-12-29); also on Civitai (model 3098149).
- **Licence:** MiniMax H3 Community License (inherits from the base model).
- **Contents:** five .safetensors LoRA files (15–79 MB), comparison MP4s, README, LICENSE, NOTICE. No code, no pickle files.
- **What it is:** SVD-truncated (rank 1–4) versions of three 4-step turbo LoRAs for MiniMax-H3 FL2VA (lightx2v v1.3, Silver Dareties v3.1, larryvrh v4). Not retrained, not faster; they save disk and download (3.72 GB down to 173 MB). Output is close but not identical. FL2VA only; text-to-video tested.
- **Network:** none (weights only).
- **Verdict:** **clean (weights only)**.
- Static audit only; files were listed, not loaded. Not a guarantee.
