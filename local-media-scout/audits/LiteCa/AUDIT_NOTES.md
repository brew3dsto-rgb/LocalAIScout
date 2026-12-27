# Static Security Audit: samynhn/LiteCa (ad-hoc review, 2026-12-27)

- **Repository:** https://github.com/samynhn/LiteCa (short link in the request resolved to this repo)
- **Default branch:** `main`
- **Audited commit:** `b123ec141e023b89f1a28c8f408c64fd35113e9e` (2026-12-18 05:16 ET, "docs: announce LiteCa acceptance to ICLR 2027"). The earlier local clone was at `1dc8211` (2026-12-04); the only change since then is README/CITATION text (ICLR 2027 acceptance). No code changed.
- **Releases / tags:** none. No GitHub releases, no tags, no release binaries. Source only, so there is no binary provenance question.
- **CI:** the only workflow is GitHub's dynamic `pages-build-deployment` for the gh-pages project page. No build or publish workflow.
- **Repo age:** created 2026-12-03 09:49 ET (about 24 days old). 5 commits on main, all by the one owner account, none signed. 424 stars, 38 forks, 6 open issues/PRs.
- **Author account:** `samynhn`, created 2019-07-04 (about 7.5 years old), 11 public repos going back to 2021 (coursework, a Docker template, a personal site, slides). University ML researcher profile. Normal long-lived history; nothing suspicious.
- **Open PRs (not merged, not audited as part of main):** #2 PPU accelerator workarounds, #3 CogVideoX adapter, #6 fix for `apply_patch` with `enable_model_cpu_offload()`. Issue #4 asks "when comfy?"; issue #5 asks for more models and an sd.cpp port.
- **Prior look:** a quick look on 2026-12-14 skipped it (ComfyUI node FLUX-only; H3 via Diffusers). This is the full review.

## What it is

LiteCa is the reference code for the paper "LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration" (arXiv 2612.06318, accepted to ICLR 2027). It is a training-free step-caching method for diffusion transformers: on skipped denoising steps it rebuilds block outputs from a compact low-rank cache (one residual cache plus K gate-weighted feature caches built from AdaLN gates), with optional Test-Time Correction. It cuts feature-cache memory by about 90-99% versus module-level caching (TaylorSeer/HiCache) and speeds up sampling.

Form: a Python library (`liteca`, `apply_patch(pipe, config)` for Diffusers), two CLI runners (`run.py`, `run_batch.py`, staged encode/diffuse/decode), and a small ComfyUI node under `integrations/comfyui/`.

Supported models:
- Diffusers: FLUX.1-dev, Qwen-Image-2512, Wan 2.1 T2V, HunyuanVideo 1.0, and MiniMax-H3 through `MiniMaxH3ModularPipeline` (Modular Diffusers).
- The H3 adapter requires plain t2va: no reference or keyframe tokens, batch size 1. So no FL2VA/Ref2VA in the upstream code.
- The repo ships no H3 runner script; H3 use is through the Python API on a Modular Diffusers pipeline.
- ComfyUI node `LiteCaPatch`: native FLUX.1 only, native Euler sampler, CFG 1, unmasked. It rejects any other model type.

## Licence

- Code: Apache-2.0 (LICENSE, NOTICE; the Diffusers CacheMixin patch derives from diffusers v0.43.0, Apache-2.0).
- No weights are shipped or linked as LiteCa weights (the method is training-free).
- Model checkpoints the runners pull: FLUX.1-dev is gated, FLUX non-commercial licence; Qwen-Image-2512 and Wan2.1-T2V-1.3B are Apache-2.0; MiniMax-H3 uses the MiniMax-H3 community licence, which excludes the EU, UK, South Korea and the US.

## Network and telemetry

- No `requests`, `urllib`, `httpx`, `aiohttp`, `socket`, curl/wget, telemetry or analytics anywhere.
- The only network path is in the standalone runners: `inference.py` calls Diffusers `pipeline_cls.download(...)` / `from_pretrained(...)`, which fetch the chosen checkpoint from huggingface.co when `--model-id` is not a local folder and `--local-files-only` is not set. This is an explicit, user-triggered model download, not phoning home.
- The library and the ComfyUI node make no network calls and do no downloads.
- Hardcoded URLs are only SPDX/repository/paper links in comments and docs. No IP addresses.

## Install hooks and scripts

- `pyproject.toml` only (setuptools build backend). No `setup.py`, `install.py`, `prestartup_script.py`, shell scripts, or postinstall hooks.
- ComfyUI node `integrations/comfyui/pyproject.toml` declares `dependencies = ["liteca==0.0.1"]`, but `liteca` is not published on PyPI (404). A Manager install of the node folder alone would fail to resolve that dependency; install the root package from the checkout first. Packaging gap, not a security issue.

## Code safety

- No `eval`, `exec`, `compile`, base64/marshal/zlib obfuscation, `subprocess`, `os.system`, or `shell=True`.
- Dynamic imports are benign: `import_module(library)` where library is restricted to "diffusers" or "transformers" from the checkpoint's model index, and `importlib.resources` to read packaged YAML presets (loaded with `yaml.safe_load`).
- `setattr` is used only to swap and restore module `forward` methods.
- No hidden files; the one PNG has no trailing data after IEND.
- No binary blobs, `.so`, or compiled extensions. Pure PyTorch.

## Dependencies

- Core: `torch>=2.2`. Extras: `diffusers`, `transformers`, `sentencepiece` (unpinned), `PyYAML>=6`.
- Unpinned extras are loose but all are well-known packages; no git URLs, no typosquat-looking names.

## Weights format

- No weights in the repo.
- `torch.load` appears twice, both with `weights_only=True`: `inference.py` reads a legacy `.bin` checkpoint on the meta device only to detect its dtype (safetensors is tried first), and `run_batch.py` reloads its own intermediate embedding/latent `.pt` files. No bare pickle loads.
- Prefer safetensors checkpoints and `--local-files-only`.

## Verdict

**clean.** No outbound calls except explicit Hugging Face checkpoint downloads by the standalone runners; no telemetry, install hooks, obfuscation, or unsafe deserialization.

## Hardware and workflow fit (16 GB cards, Linux, CUDA 12.8-13.x)

- Pure PyTorch (plus small float64 SVD/eigh on tiny gate tables). No custom CUDA kernels, so it runs on sm_120 (RTX 5070 Ti) and sm_89 (RTX 4070 Ti SUPER) with any PyTorch build for CUDA 12.8-13.x. A third-party comment on issue #5 reports plain PyTorch running on an sm_120 laptop GPU with CUDA 13.0.
- No quantization code. Cache precision follows the model dtype (`cache_precision="model"`) or the adapter reference precision. Nothing NVFP4/FP8/INT8 specific; quantized ComfyUI checkpoints are not handled by the FLUX-only node.
- Linux: yes. No sudo needed (pip install into a venv). Fully local; no content filtering in the code.
- VRAM: LiteCa reduces the extra cache memory, not the model size. Paper numbers (Blackwell RTX Pro 6000): MiniMax-H3 TaylorSeer cache 19.56 GiB vs LiteCa rank 3 0.78 GiB; at 1344x768, 124 frames the paper's peak-memory chart is drawn against a 96 GiB budget, i.e. the reference H3 runs are full-precision research settings. The upstream runners load bf16/fp16/fp32 Diffusers checkpoints and have no quantized loading path, so upstream H3 through Modular Diffusers is not a realistic 16 GB route. FLUX.1-dev / Qwen-Image in bf16 are tight on 16 GB without offload, and open PR #6 reports `apply_patch` currently breaks with `enable_model_cpu_offload()`.
- Scout target: step caching speeds up multi-step diffusion sampling (a speed target), not detail/upscale directly.
- Already covered elsewhere: tela v0.6.1 ships a native LiteCa step cache for MiniMax-H3 (`--step-cache liteca`, 10+ step deterministic ODE schedules; docs claim 1.56x-1.88x DiT on 25-step Base H3), and it works with the INT8/quantized H3 checkpoints already in use. ComfyUI-MAINodes (audited clean earlier) has an `H3LiteCa` node for Base H3 including FL2VA/Ref2VA and int8_convrot. A third-party ComfyUI port, WASasquatch/liteca-comfyui (Registry id `liteca-comfyui`, v0.1.6, Apache-2.0), claims H3/Qwen/FLUX/Wan support; it has not been audited here.

## Recommendation

Do not test the upstream repo on the 16 GB rig. It is clean, but its ComfyUI node is FLUX.1-only, and its H3 path is plain t2va through Modular Diffusers with full-precision checkpoints and no runner. For H3 speed, use tela's built-in `--step-cache liteca` (already audited with tela v0.6.1) or, if a ComfyUI node is wanted, audit WASasquatch/liteca-comfyui first.

## Offline first run

`firejail --net=none -- python run.py --model flux --model-id /path/to/local/flux --local-files-only --prompt "..."` or `unshare -rn python run.py ...` (bring loopback up if a local server is needed). Download checkpoints beforehand. No sudo needed.

Code was inspected statically on an isolated box and never executed. A static audit is not a guarantee.
