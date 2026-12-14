# Note: LiteCa (2026-12-14)

- Repo: https://github.com/samynhn/LiteCa (Apache-2.0, created 2026-12-03, 4 commits, one author). Paper code for memory-light feature caching (FLUX, Wan 2.1, HunyuanVideo, MiniMax-H3).
- Quick look only: no outbound calls besides diffusers from_pretrained in inference.py; torch.load uses weights_only=True.
- Skipped: the ComfyUI node supports only native FLUX.1; MiniMax-H3 support is through Modular Diffusers research scripts, not a ComfyUI or tela path. Not reported.
