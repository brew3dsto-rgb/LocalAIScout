# NVlabs/AnyFlow branch anyflow2-comfyui (31a2830, 2026-12-06) static audit
Repo created 2026-03-24, NVIDIA research (NVlabs), ~495 stars, Apache-2.0 (main); branch has no LICENSE file; HF (Hugging Face) LoRAs (low-rank adaptations) dc-ai/AnyFlow2-LoRA-Collections Apache-2.0.
Code: 4 small python files (nodes.py, patch.py, basis.py). Imports only torch + comfy internals. No network, no eval/exec, no subprocess, no install hooks, no requirements.
Weights: .pt (pickle) LoRAs, 2.78 GB each, loaded via comfy.utils.load_torch_file(safe_load=True) => torch.load weights_only=True. Residual pickle risk; keep torch >= 2.10.
Needs ComfyUI >= 0.47.0 native H3 nodes. README uses bf16 base; INT8 (8-bit integer)/NVFP4 (NVIDIA 4-bit floating point) base compatibility untested.
Verdict: clean (note pickle weights).