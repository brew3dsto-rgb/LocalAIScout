# Static audit 2026-12-24: SnapRef-Moss-v4 (v4.1.0)

- Repo & Weights: https://huggingface.co/0ppxnhximxr/SnapRef-Moss-v4 (commit `05ca53f`, 2026-12-23)
- Licence: Apache-2.0 (`LICENSE`, both root and `comfyui/ComfyUI-SnapRef-Moss/LICENSE`)
- Method: Static clone (`GIT_LFS_SKIP_SMUDGE=1`) and grep scan of `comfyui/ComfyUI-SnapRef-Moss/` and repository file list. Nothing was installed or executed.

## Findings
- Adapter weights are pure `.safetensors` (`snapref_moss_v4.safetensors` 2.91 GB FP32 and `snapref_moss_v4_fp8.safetensors` 740 MB FP8) with `SHA256SUMS`. No pickle weight files.
- `pyproject.toml` has no mandatory external deps; optional `background = ["onnxruntime", "huggingface_hub"]`.
- `core/matting.py` checks local paths first (`SNAPREF_MOSS_ISNETIS`, `models/snapref_moss/isnetis.onnx`, `models/onnx/isnetis.onnx`), then calls `huggingface_hub.hf_hub_download("skytnt/anime-seg", "isnetis.onnx")` (~170 MB Apache-2.0 ONNX matting model) if `onnxruntime` is installed and `SNAPREF_MOSS_NO_DOWNLOAD=1` / `HF_HUB_OFFLINE=1` are not set.
- `nodes.py` uses `aiohttp.web` solely to register a local ComfyUI server route. Zero telemetry, eval/exec, or obfuscation.

## Verdict: clean but phones home (optional first-run Hugging Face download of `skytnt/anime-seg/isnetis.onnx` when `onnxruntime` matting is used without a local file; disabled via `SNAPREF_MOSS_NO_DOWNLOAD=1` or `HF_HUB_OFFLINE=1`). A static audit is not a guarantee.
