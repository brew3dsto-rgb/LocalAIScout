# Audit: Minimax-H3-Temporal-Latent-Upscaler node pack + BobMcoy/MinimaxH3_Temporal_Upscaler4x weights (2026-12-14)

Static audit only: code was read on an isolated box, never run, built or installed. A static audit is not a guarantee.

- Node repo: https://github.com/HyRo34/Minimax-H3-Temporal-Latent-Upscaler (HEAD 240ba87, 2026-12-14 2:35 AM ET; README says v2.0.0)
- Weights: https://huggingface.co/BobMcoy/MinimaxH3_Temporal_Upscaler4x (created 2026-12-08 4:06 PM ET, updated 2026-12-14 2:40 AM ET), fine-tuned from George0667/MiniMax_Temporal_Upscaler
- Licence: node code MIT (LICENSES/LBH-MIT.txt, adapted from LBH-123-AI's H3 latent upscaler); weights CC-BY-NC-4.0 (non-commercial).
- Repo age / author: node repo first commit 2026-11-20 (about 3 weeks old), 9 commits, one maintainer (HyRo34). Weights repo has 4 commits by one uploader. Young, single-maintainer projects.
- Release binaries: none. Pure Python node pack, no compiled code.

## Findings
- Network: none. No requests/urllib/httpx/aiohttp/socket, no hardcoded URLs or IPs (only the repo link in pyproject.toml), no telemetry.
- Hidden downloads: none. Weights must be placed by hand in models/h3_temporal_models/ (and the optional LBH spatial upscaler in models/latent_upscale_models/).
- Install-time: pyproject.toml with a single dependency (safetensors), no build hooks, no setup.py, no install.py.
- eval/exec/base64/subprocess/pickle: none (only torch .eval() on the model).
- Weights: two .safetensors files (V1 and V2, about 659 MB each, bf16). No .pt/.ckpt/.bin pickle files. Safetensors headers not inspected beyond the published metadata.

## Verdict: clean
