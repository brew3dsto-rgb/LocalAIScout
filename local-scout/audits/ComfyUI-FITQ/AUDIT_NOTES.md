# Audit: ComfyUI-FITQ + IHaBiS/MiniMax-H3-FITQ weights (2026-12-13)

Static audit only: code was read on an isolated box, never run. A static audit is not a guarantee.

- Repo: https://github.com/IHaBiS02/ComfyUI-FITQ (HEAD 69132c8, 2026-12-13 12:02 AM ET, "Add Windows native CUDA support...")
- Weights: https://huggingface.co/IHaBiS/MiniMax-H3-FITQ (created 2026-12-12 10:00 AM ET, last modified 2026-12-13 12:47 AM ET)
- Licence: plugin Apache-2.0; weights "other" (MiniMax-H3 community licence, derived from Comfy-Org/MiniMax-H3 and Lakonik/pi-H3).
- Repo age / author: repo created 2026-12-11 9:44 PM ET (about 1.5 days old), 0 stars, 50 commits all by one author (IHaBiS02). Very new, single maintainer: treat as experimental.
- Release binaries: none. No prebuilt .so/.dll/.whl in the repo. CUDA kernels ship as source (fitq_comfy/csrc/*.cu, *.cpp) and are compiled locally on first use through NVRTC (ctypes) or nvcc/g++ when present. Output is cached under the checkout's .cache/comfyui-fitq or $FITQ_CACHE_DIR / ~/.cache/comfyui-fitq.

## Findings
- Network: none in the node runtime (fitq_comfy/*). No requests/urllib/httpx/aiohttp/socket use, no hardcoded URLs or IPs, no telemetry or analytics.
- Network appears only in optional maintainer scripts under scripts/ (vast.ai cloud quantize/benchmark shell scripts, Hugging Face upload/download helpers, git clone of ComfyUI/ComfyUI-GGUF). ComfyUI never imports these; do not run them.
- Install-time: pyproject.toml uses plain setuptools, no custom build hooks, no setup.py, no post-install. __init__.py only imports NODE_CLASS_MAPPINGS.
- subprocess: only in cuda_rt.py to query the CUDA assembler version and compile kernels with nvcc/ptxas/g++ (local toolchain), plus benchmark scripts.
- eval/exec/base64/marshal: none (only torch .eval()).
- Pickle: torch.load only in quantizer/calibration scripts, always with weights_only=True. The HF repo has two small benchmark cond-cache .pt files (benchmarks/cache/*.pt): not needed for inference, do not download them. All model files are .safetensors.
- Dependencies: torch>=2.4.0, numpy>=1.26.0, safetensors>=0.4.3, comfy-kitchen>=0.2.0 (Comfy-Org's own package). Unpinned lower bounds, no typosquats.
- ComfyUI integration: registers the FITQ weight format through comfy-kitchen; loads with the standard Load Diffusion Model / Load CLIP nodes. Only one visible node (FITQInfo).

## Verdict: clean
No network calls, no hidden downloads, no obfuscation in the runtime path. Caveat: kernels are compiled on the machine from bundled CUDA source, and the project is about a day old with one author.
