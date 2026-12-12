# ComfyUI-DWD-UltraFrame v1.2.2 / HEAD f3eab37: static audit 2026-12-12 (diff from v1.1.3)

- Repo: https://github.com/Relic-Studios/ComfyUI-DWD-UltraFrame. v1.2.0 2026-12-07 11:36 AM ET, v1.2.2 2026-12-08 2:02 AM ET, HEAD 2026-12-09 12:38 AM ET. Previous audit: v1.1.3 (clean but phones home, see ComfyUI-DWD-UltraFrame).
- Licence: AGPL-3.0-or-later (GNU Affero General Public License).
- New since v1.1.3: a 56-second continuous video-and-audio "Extend" workflow (07, zero re-encode through the 5B video VAE) built from new nodes (extend_nodes.py: splice, save/load latent, join), a pixel post-processing module (dwd_runtime/pixel_post.py), an expanded download_models.py (adds the latent upscaler and text-encoder choices), and training/benchmark scripts.
- VRAM: the author targets 24 GB cards (INT8 UNet plus NVFP4 AWQ text encoder) and lists nothing for 16 GB, so fit on one 16 GB card is untested.
- Method: static read of git diff v1.1.3..origin/HEAD. Nothing was installed or run.

## Findings
- extend_nodes.py, nodes.py, pixel_post.py: no requests, urllib, socket, subprocess, eval/exec, base64 or hardcoded URLs added. Imports are torch, safetensors, folder_paths and the standard library.
- download_models.py (run by hand) downloads weights from huggingface.co with hf_hub_download or urllib and checks size and SHA-256 (skippable with a flag). The node-side auto-download behaviour from v1.1.3 is unchanged.
- The training scripts and notebook are dev-only and not loaded by ComfyUI.

## Verdict: clean but phones home (same Hugging Face weight download as v1.1.3). A static audit is not a guarantee.
