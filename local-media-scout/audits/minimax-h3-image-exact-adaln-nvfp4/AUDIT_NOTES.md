# Static audit 2026-12-24: minimax-h3-image-exact-adaln-nvfp4

- Repo: https://github.com/lepetitprince716-prog/minimax-h3-image-exact-adaln-nvfp4 (commit `837f812`, pushed 2026-12-24; repo created 2026-11-19; author account created 2026-03-04, 56 public repos)
- Weights: https://huggingface.co/kefallrain/MiniMax-H3-Image-Exact-adaLN-NVFP4 (`minimax_h3_image_exact_adaln_nvfp4.safetensors`, 12.61 GB, updated 2026-12-24)
- Licence: MIT for scripts and workflows (`LICENSE`); weights governed by `LICENSE-MODEL.md` (MiniMax-H3-Image Community License Agreement, which includes geographic exclusions in Section I.5).
- Method: Static clone and grep scan of repository + Hugging Face file listing check. Nothing was installed or executed.

## Findings
- Pure build scripts, ComfyUI JSON workflows (zero custom nodes required), and a single `.safetensors` diffusion checkpoint on Hugging Face (no pickle `.pt`/`.ckpt`/`.bin` files).
- Zero network calls in quantization/workflow code. Only `subprocess` usage is in `tools/privacy_scan.py` (local git secret scanner) and CI workflow `.github/workflows/privacy.yml`.
- No `setup.py`, `install.py`, postinstall hooks, obfuscated/base64 payloads, or `eval`/`exec`.

## Verdict: clean. A static audit is not a guarantee.
