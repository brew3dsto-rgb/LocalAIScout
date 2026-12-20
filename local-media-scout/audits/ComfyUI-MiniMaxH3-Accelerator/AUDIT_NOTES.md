# ComfyUI-MiniMaxH3-Accelerator v1.1.0: static audit 2026-12-16

- Repo: https://github.com/skolastick/ComfyUI-MiniMaxH3-Accelerator (MIT). Created 2026-12-15 12:43 PM ET; HEAD 9ced63c 2026-12-15 7:39 PM ET; 5 commits.
- Author history: brand-new GitHub account (created 2026-12-14), this is its only public repo, no followers. Treat as unproven.
- Release binaries: none (pure Python node). Listed on the Comfy registry.
- What it does: one ComfyUI node with presets Balanced / Max Speed / Reference Cache Only. Residual Forecast skips some H3 model calls by extrapolating from earlier steps; Reference Cache keeps 4-bit cached attention keys/values for reference images, video and audio in system RAM. Author benchmarks on an RTX 3090 Ti: 1.48x to 3.21x faster sampling.
- Method: static read of all code. Nothing was installed or run.

## Findings
- Node code (__init__.py, ref_kv_cache.py, about 1,570 lines) imports only torch, logging, math, sys and ComfyUI internals. No network, file writes, subprocess, eval/exec, base64 or dynamic imports. getattr calls only read ComfyUI sampler attributes.
- pyproject.toml declares no dependencies; no setup.py or install hooks.
- benchmarks/ scripts talk to a local ComfyUI server (urllib/aiohttp to the server address you pass); they are optional and not loaded by the node.
- No weights shipped. Uses ComfyUI's own models and attention settings; Reference Cache needs CUDA plus ComfyUI's comfy-kitchen ops.

## Verdict: clean. Caveat: very new author account. Speed presets change the output (compare with Stock using Ctrl+B). A static audit is not a guarantee.
