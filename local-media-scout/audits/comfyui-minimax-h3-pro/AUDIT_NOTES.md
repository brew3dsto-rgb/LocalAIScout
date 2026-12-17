# comfyui-minimax-h3-pro v0.8.3: static audit 2026-12-17

- Repo: https://github.com/bardisty/comfyui-minimax-h3-pro (GPL-3.0). Repo created 2026-12-07; author account since 2013 with 8 public repos; 101 commits by the author, 6 co-authored by an AI coding assistant. Small project (3 stars).
- Version audited: v0.8.3 (3eb3d16, 2026-12-16 5:37 PM ET); v0.8.2 2026-12-15 11:39 PM ET. No release binaries (pure Python + JS).
- What it does: "Fast Sampling (H3 Pro)" node (MODEL -> MODEL) patches ComfyUI's MiniMax-H3 (H3) model with INT8 attention and Sol-Attn sparse attention; author numbers on an RTX 5080 16 GB with 64 GB RAM: 768p 8-step text-to-video 28.4 -> 9.0 s per step (auto, 3.2x) or 13.2 s (dense int8, 2.1x); 2K hi-res pass 7 min 39 s -> 1 min 23 s (auto) or 3 min 08 s (dense int8). SSIM (structural similarity) vs stock at 2K: 0.92 auto, 0.98 dense int8. Also prompt helper nodes, Remake chunked sampler, hi-res pass.
- Method: static read of about 8,700 lines of Python plus web JS. Nothing was installed or run.

## Findings
- Hosted API (optional): the Context-IR, Remake Prompt and H3-Image Prompt nodes can call the Anthropic Claude API (key from a key file, ANTHROPIC_API_KEY or the vendor CLI login) and send prompts and reference images (base64 JPEG) to it. Each of those nodes also offers a "local LLM" provider. The Fast Sampling node does not use any network.
- First-use downloads: prompt-guide text files from github.com at a pinned commit, and MiniMax-H3-Image-PE prompt files from huggingface.co/MiniMaxAI/MiniMax-H3-Image-PE at a pinned commit with SHA-256 checks. Text only.
- Dependency: anthropic>=0.120.0 (lower bound only) is installed even if Claude is never used.
- No telemetry, eval/exec, obfuscation, pickle loads, compiled extensions or install-time hooks.

## Verdict: clean but phones home (optional Anthropic API for prompt nodes; pinned text downloads from github.com / huggingface.co). Fast Sampling alone is fully local. A static audit is not a guarantee.
