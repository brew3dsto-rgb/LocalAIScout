# Audit: AlibabaResearch/SparkDiffusion

Audited 2026-12-20 on the box (static review only; no code executed).

- **url**: https://github.com/AlibabaResearch/SparkDiffusion
- **version**: HEAD (created 2026-12-17, pushed 2026-12-17; 308 stars)
- **verdict**: clean but phones home
- **licence**: Apache-2.0
- **author**: AlibabaResearch organization (GitHub since 2022-07-15, 41 public repos, 523 followers)
- **ci / packaging**: Standard `pyproject.toml` (`setuptools.build_meta`), zero install-time hooks, no prebuilt release binaries. `requirements.txt` uses lower-bounded dependencies including `triton>=3.4.0` (native FP8 MMA lowering for Blackwell `sm_120`) and `wandb>=0.15.0`.
- **network / phones home**:
  1. Optional Weights & Biases (`wandb`) training telemetry if training callbacks are enabled (disable with `WANDB_MODE=disabled`).
  2. Optional Google Cloud Storage (`urllib.request`) dataset transport in `sparkstreamer/data/transport.py` for cloud training datasets (unused during local inference).
- **weights / pickle caution**: `sparkdiffusion/utils/umt5.py` and `sparkdiffusion/utils/model_utils.py` fall back to `torch.load(..., weights_only=False)` if `weights_only=True` fails on legacy `.pth` checkpoints. Use native `.safetensors` Wan checkpoints only.
- **obfuscation / eval**: Zero obfuscation, zero `eval()`/`exec()` calls (only `model.eval()`).
- **tiers**: 5090-3090-96gb, 5090, 3090
