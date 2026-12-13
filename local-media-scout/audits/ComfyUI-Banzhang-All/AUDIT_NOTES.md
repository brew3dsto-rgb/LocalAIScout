# Audit: ComfyUI-Banzhang-All

Audited 2026-12-08 on the box (static review only; no code executed).

- **url**: https://github.com/alinuo666/ComfyUI-Banzhang-All (via @SD_Tutorial https://x.com/SD_Tutorial/status/2130218950915244335)
- **version**: HEAD 00cf410 (2026-12-08); 48 commits since 2026-11-12
- **verdict**: rejected
- **licence**: GPL-3.0
- **author**: alinuo666, account 2024-09, 5 public repos.
- **why rejected**:
  - At ComfyUI start it auto-runs `pip install` for missing packages (banzhang_dep_installer.py, banzhang_compat_guard.py, banzhang_translator/__init__.py), incl. --extra-index-url https://pypi.nvidia.com; opt-out only via BANZHANG_NO_AUTO_PIP=1.
  - Background auto-download of ffmpeg/ffprobe executables at startup (banzhang_ffmpeg_boot.py, started from __init__.py:1023) when none is on PATH, from gyan.dev / johnvansickle.com / BtbN GitHub and a third-party proxy https://gh-proxy.com/...; opt-out BANZHANG_NO_FFMPEG_DL=1.
  - Auto-downloads pickle weights (RIFE flownet.pkl) from hf-mirror.com and loads them with torch.load(..., weights_only=False) (core/banzhang_rife_engine.py:269) = arbitrary code execution risk if the mirror is tampered with.
  - Monkey-patches ComfyUI's KSampler (banzhang_ksampler_patch.py) and registers many aiohttp routes; trust_remote_code=True in the translator.
  - Optional hosted-API nodes (OpenAI, DeepSeek, Moonshot, DashScope, Volcengine, SiliconFlow, Zhipu, Baidu Qianfan, NVIDIA build) — off-brief.
  - Very large, Windows-centric all-in-one pack; too much surface to clear statically.
