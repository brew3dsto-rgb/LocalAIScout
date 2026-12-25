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

---

# Diff audit 2026-12-24: v7v (`v7u..v7v`)

- Repo: https://github.com/ratneshjha/Clapboard (release `v7v`, commit `c06db69`, 2026-12-23)
- Licence: MIT
- Scope: 6 files changed (+93 / -19 lines): `README.md`, `app.py`, `build-windows.bat`, `h3.py`, `static/index.html`, `writer.py`. Adds one-click local `llama.cpp` preset (`http://127.0.0.1:8080/v1`), chained-still toggle, headshot resend on chained stills, and Place photo priority/lighting fixes.
- Findings: Zero new external URLs, telemetry, eval/exec, or install hooks. Unchanged phones-home behaviour: communicates with local ComfyUI/Ollama/llama.cpp, with optional external API endpoint only if configured by the user.

## Verdict: clean but phones home (local ComfyUI/Ollama/llama.cpp endpoints; optional external LLM API only if configured). A static audit is not a guarantee.

## Incremental Diff Audit (2026-12-25, release `v7y`, commit `c3dc661`)
- **Diff range:** `v7v..v7y` (7 files: `app.py`, `h3.py`, `writer.py`, `static/index.html`, `static/hi.js`, `README.md`, `README.hi.md`).
- **Changes:** Adds Locations used panel on Story tab, Ollama Reasoning choice, fixes unticking writer costume planning when a costume list already exists, and prompts characters without outfit photos/written costumes to wear their own clothes.
- **Security check:** Zero new external domains, telemetry, or install hooks; retains prior verdict (optional cloud LLM / fal.ai endpoints alongside local Ollama/llama.cpp + local ComfyUI).
- **Verdict:** **clean but phones home (optional)**
