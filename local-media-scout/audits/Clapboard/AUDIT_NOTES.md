# Audit: ratneshjha/Clapboard

Audited 2026-12-20 on the box (static review only; no code executed).

- **url**: https://github.com/ratneshjha/Clapboard
- **version**: v7u (HEAD pushed 2026-12-20; created 2026-12-15; 69 stars)
- **verdict**: clean but phones home
- **licence**: MIT
- **author**: ratneshjha (GitHub account since 2016-05-29, 3 public repos)
- **ci / packaging**: Pure Python Flask web app (`http://127.0.0.1:7860`). No `setup.py` or build hooks. Minimal `requirements.txt` (`flask>=3.0`, `requests>=2.31`, `imageio-ffmpeg>=0.5`, `json-repair>=0.30`).
- **network / phones home**:
  1. Local mode talks only to `http://127.0.0.1:11434` (Ollama) and `http://127.0.0.1:8188` (ComfyUI).
  2. Optional cloud endpoints in `writer.py` (`generativelanguage.googleapis.com`, `integrate.api.nvidia.com`) and `cloud.py` (`queue.fal.run`, `rest.alpha.fal.ai`, `api.ideogram.ai`) are contacted only if the user selects cloud providers and supplies API keys.
- **subprocess / hygiene**: `subprocess` is used only for `ffmpeg` (clip stitching/probing/audio extraction) and `xdg-open`. Zero `eval`/`exec`, zero pickle weights. Minor hygiene note: `tools/__pycache__/voice_check.cpython-313.pyc` is committed in git; delete `__pycache__` before running.
- **tiers**: 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090
