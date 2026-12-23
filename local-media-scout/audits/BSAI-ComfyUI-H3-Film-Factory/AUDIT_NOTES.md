# xm6018924/BSAI-ComfyUI-H3-Film-Factory: static audit 2026-12-23

- Repo: https://github.com/xm6018924/BSAI-ComfyUI-H3-Film-Factory (created 2026-08-20; HEAD `8dec4d6`, 2026-12-23; 16 stars)
- Licence: MIT
- Author: xm6018924 (account created 2026-07-14, 50 public repos, 17 followers).
- Release binaries: none; no GitHub Actions workflows.
- Method: static read only. Nothing was installed or run.

## Findings
- `prestartup.py` globally monkeypatches ComfyUI's `aiohttp.web_urldispatcher.StaticResource._handle` and `FileResponse` internals at startup (aimed at Windows Python 3.13 workarounds).
- `extender.py` (5,000+ lines) runs `subprocess.run` invoking `wsl -l -q`, `ps -eo pid,cmd`, and `kill -9` against processes, and references `.pt` / `.pth` files alongside `.safetensors`.
- Heavy Windows/WSL assumptions and invasive startup/process-management behavior make this unsuitable for a clean local Linux ComfyUI install.

## Verdict: rejected. A static audit is not a guarantee.
