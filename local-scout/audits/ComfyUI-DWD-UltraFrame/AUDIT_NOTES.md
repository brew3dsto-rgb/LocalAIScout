# Relic-Studios/ComfyUI-DWD-UltraFrame v1.1.3 (c47ed7c, 2026-12-07 02:33 UTC) static audit
Repo created 2026-12-06, 8 commits, single author Relic-Studios, 4 stars. Licence AGPL-3.0-or-later (pyproject/README/LICENSE; GitHub shows NOASSERTION). No binaries; CI (automated build) = Comfy registry publish only.
requirements empty, no install hooks. No eval/exec/subprocess/torch.load; weights are safetensors (DWD_Ultraframe.safetensors 2.74 GB, HF (Hugging Face) Relic-Studios/DWD-UltraFrame, AGPL-3.0).
PHONES HOME: nodes.py _ensure_ultraframe_adapter_path auto-downloads DWD_Ultraframe.safetensors from huggingface.co (hf_hub_download, fallback urllib to HF_ADAPTER_URL) when missing; node input auto_download_if_missing defaults True; no revision pin and no SHA check in node path (download_models.py does SHA-256 check).
VRAM: author lists 24 GB minimum (RTX 3090/4090) with ComfyUI dynamic offload; 16 GB untested.
Verdict: clean but phones home. Caution: brand-new single-author repo.