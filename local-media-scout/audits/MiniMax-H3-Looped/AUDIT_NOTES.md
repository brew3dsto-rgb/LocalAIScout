# Static Security Audit — ModelsLab/MiniMax-H3-Looped

- **Repository:** https://github.com/ModelsLab/MiniMax-H3-Looped (HEAD pushed 2026-12-26) | Weights: https://huggingface.co/ModelsLab/MiniMax-H3-Looped
- **Author / Repo age:** Organization `ModelsLab` (created 2023-11-09, 47 public repos); repo created 2026-12-25 (4 stars).
- **Licence:** MiniMax-H3 Community License (`license:other` on HuggingFace; no `LICENSE` file is present in the GitHub repo itself).
- **Release binaries:** Source-only Python/Diffusers package and CLI (`infer.py`); no compiled binaries.
- **Dependencies & install scripts:** `requirements.txt` uses unpinned `>=` bounds (`torch>=2.5.0`, `diffusers>=0.40.0`, `transformers>=4.51.0`, `accelerate>=1.0.0`, `safetensors>=0.4.5`, `huggingface-hub>=0.28.0`, `Pillow>=10.0.0`, `numpy>=1.26.0`, `soundfile>=0.12.1`, `einops>=0.8.0`). No `setup.py` or post-install hooks. **Caveat:** README instructs installing `pip install git+https://github.com/Lakonik/LakonLab.git` without a pinned commit hash; pin and inspect that repo before installing.
- **Network calls:** `looped_h3/modeling_utils.py` and `looped_h3/adapter.py` call `huggingface_hub.snapshot_download` and `hf_hub_download` to fetch checkpoints from `huggingface.co` when passed a HuggingFace repo ID instead of a local directory path. Zero telemetry, zero analytics, zero ModelsLab API calls in the inference code.
- **Obfuscation / eval / pickle:** Zero obfuscated code, zero `eval`/`exec`, zero `subprocess`/`os.system`, zero pickle weights (all HuggingFace checkpoints are `.safetensors`).
- **Verdict:** `clean but phones home` (contacts `huggingface.co` via `huggingface_hub` unless a local directory path is supplied; note the unpinned `LakonLab` git install).
- **Note:** Code was statically inspected on an isolated box and never executed. A static audit is not a guarantee. Start offline first (`firejail --net=none` or `unshare -rn`).
