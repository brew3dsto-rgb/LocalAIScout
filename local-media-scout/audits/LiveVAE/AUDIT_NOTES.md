# MeiGen-AI/LiveVAE: static audit 2026-12-23

- Repo: https://github.com/MeiGen-AI/LiveVAE (created 2026-11-24; HEAD `1f32b0b`, 2026-12-23; 35 stars)
- Weights: https://huggingface.co/MeiGen-AI/LiveVAE (uploaded 2026-12-23; `h3/decoder.safetensors` 2.4 GB, `h3/encoder.safetensors` 1.5 GB, `h3_fp8/`, `wan2.2/decoder.safetensors` 2.3 GB, `wan2.2/encoder.safetensors` 2.4 GB — all `.safetensors`)
- Licence: Apache-2.0 (repo `LICENSE`); HuggingFace weights list `license:other` (includes `LICENSE` and `NOTICE` files per distilled model family).
- Author: MeiGen-AI organization (created 2025-05-27, 18 public repos, 708 followers).
- Release binaries: none. Pure Python/PyTorch CLI (`infer.py`), no GitHub Actions release binaries.
- What it does: Streaming video Variational Autoencoder (VAE) built on causal window attention, distilled from pretrained MiniMax-H3 and Wan 2.2 VAEs. Drop-in encoder/decoder replacement in the same latent space (4.6x BF16 / up to 11.2x at 720p and 13.4x at 1080p with FP8 LiveVAE-Opt on MiniMax-H3; 3.2x on Wan 2.2).
- Method: static read only. Nothing was installed or run.

## Findings
- Network calls: zero (`requests`, `urllib`, `httpx`, `aiohttp`, `socket`, `curl`, `wget`, `huggingface_hub`, telemetry/analytics all absent from Python source).
- Install-time scripts: none (`pyproject.toml` sets `[tool.uv] package = false`; no `setup.py` or postinstall hooks). Dependencies are pinned (`torch==2.7.1`, `torchvision==0.22.1`, `natten==0.21.0+torch270cu126`, `triton==3.3.1`, `numpy>=1.26,<3`, `safetensors>=0.4`; optional `fp8` extra pins `transformer_engine[pytorch]==2.8.0`). Note: default wheel URLs target `cu126`, so CUDA 12.8–13.x setups should use matching PyTorch/NATTEN builds.
- Obfuscation / exec / eval / base64: none (`compile` matches are strictly `torch.compile` / `nn.Module.compile`).
- Weights / pickle: all pretrained model weights on HuggingFace are `.safetensors`. `infer.py` loads local intermediate `.pt` latent files with `torch.load(path, map_location="cpu", weights_only=True)`.

## Verdict: clean. A static audit is not a guarantee.
