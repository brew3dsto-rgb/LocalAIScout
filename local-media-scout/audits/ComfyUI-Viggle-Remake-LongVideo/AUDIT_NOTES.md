# Audit: Viggle Remake swap + long-video node pack (2026-12-29)

Static read only; no code was run. A static audit is not a guarantee.

## Components
1. **SGUN-father/ComfyUI-Viggle-Remake-LongVideo** (https://github.com/SGUN-father/ComfyUI-Viggle-Remake-LongVideo), HEAD 6376b18 (2026-11-09). Nodes: Viggle Remake Conditioning, Viggle Remake Noise, Viggle Remake Long Video (class `ViggleRemakeLongVideoByShenGun`).
2. **Viggle/Viggle-Remake** on Hugging Face (https://huggingface.co/Viggle/Viggle-Remake), last commit 2026-11-07: swap/edit LoRAs, merged INT8 and GGUF transformers, official ComfyUI node and an optional agent (MCP) worker. Code files and model listing were read; weights were not downloaded.

## Repo facts
- Node pack: Apache-2.0; created 2026-11-09; 3 commits; author account from 2023 with 7 public repos. No releases, no binaries.
- Model repo: weights under the MiniMax H3 Community License (note its territory exclusions and use policy); code under Apache-2.0 (LICENSE-CODE).
- Weight formats: safetensors (LoRAs 0.67-3.77 GB; INT8 merged transformer 21.0 GB) and GGUF (Q4_K_M 14.3 GB, Q6_K 17.6 GB, Q8_0 22.3 GB). No pickle weights.

## Findings
- Node pack: no network calls, no telemetry, no automatic downloads, no eval/exec/base64, no install hooks, no extra dependencies. Uses ComfyUI's built-in MiniMax H3 context windows (needs ComfyUI 0.44.0 or newer).
- Official ComfyUI node in the model repo: imports only torch and ComfyUI modules; no network calls, no pickle loading.
- `inference/sample.py` (diffusers reference script): loads models with `from_pretrained` (Hugging Face download if a repo id is given instead of a local path); dependencies pinned, diffusers pinned to a git commit.
- `mcp/` agent worker: optional, not part of this recommendation. It downloads with `snapshot_download`, and its agent setup is built around hosted coding agents. Do not install it for a local-only setup.

## Verdict
**clean** for the LoRA/INT8/GGUF weights, the official ComfyUI node and the long-video node pack. The optional `mcp/` agent worker is excluded.
