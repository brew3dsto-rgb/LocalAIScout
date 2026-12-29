# Audit: alisson-anjos/ComfyUI-BFSNodes v1.126.0 (TARA temporal reference node) (2026-12-29)

Static read only; no code was run. A static audit is not a guarantee.

- **Repo:** https://github.com/alisson-anjos/ComfyUI-BFSNodes, HEAD e378feb (2026-12-27, v1.126.0, TARA-H3 v0.8.6). Created 2026-03-17, 388 commits. Author account from 2022 with 51 public repos and other audited H3 work.
- **Licence:** GPL-3.0.
- **TARA LoRA:** https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI (`loras/base_loras_ignore/minimax_h3_motion_transfer_tara_v1.0_ref2va.safetensors`, 620 MB safetensors; same repo already checked weights-only for Motion Transfer v2.0).
- **Dependencies:** torch, numpy, Pillow, safetensors, librosa, opencv-python, scenedetect (unpinned, well-known names).
- **Install hooks / obfuscation:** none; base64 is used only for local preview thumbnails; "telemetry" in the code is a local ComfyUI progress panel callback, not a network call.

## Network contacts (why it phones home)
1. **TARA native kernel bootstrap** (`minimax_h3_temporal_bootstrap.py`): on first use of a native kernel backend it downloads a 4.4-4.7 MB prebuilt CUDA library for the card's architecture (Linux sm_80/86/89/90/100/120) from the GitHub release `temporal-native-8e98183...` of `alisson-anjos/comfy-kitchen`, plus `temporal_attention.py`, LICENSE and NOTICE from raw.githubusercontent.com at a pinned commit. Every file is SHA-256 pinned and checked before loading; the binary is checked before any downloaded Python is imported. The release assets are published by `github-actions[bot]` (CI-built). If no binary matches and `nvcc` is installed it builds from pinned source instead. Requires an NVIDIA driver supporting CUDA 13.0. Non-native backends (flash partitions, flex, sage) need no download.
2. **BFS Shot Planner:** downloads SAM 3.1 (`sam3.1_multiplex_fp16.safetensors`, 1.7 GB) from huggingface.co/Comfy-Org/sam3.1 if missing from models/checkpoints.
3. **Sapiens2 option:** downloads facebook/sapiens2-seg-0.4b (1.6 GB) from Hugging Face on first use.

## Verdict
**clean but phones home** (the three optional first-use downloads above; no telemetry). Pre-place models and use a non-native attention backend for a fully offline run.
