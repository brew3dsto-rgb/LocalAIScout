# ComfyUI-Mie-Tela 0.19.4 / 0.19.5: static diff audit 2026-12-16

- Repo: https://github.com/MieMieeeee/ComfyUI-Mie-Tela (MIT in pyproject.toml). Earlier audits: 0.14.0 (2026-12-11), 0.19.3 (2026-12-15).
- 0.19.4 (e46b464) 2026-12-15 11:25 PM ET: tela 0.5.22 support. 0.19.5 (b742d37) 2026-12-16 2:27 AM ET: Linux runtime recovery fix. Diff e305161..b742d37: 26 files, about 2,560 lines added (mostly an example workflow and tests).
- Method: static read of the diff. Nothing was installed or run.

## Findings
- New runtime_release.json lists tela v0.5.22 archives from github.com/sfumato-ai/tela/releases, each with a pinned SHA-256; install.py checks the hash before use and can install from a local offline archive.
- install.py loads the local NVIDIA driver library with ctypes only to read the driver CUDA version. Worker code uses ctypes to read preview frames from the tela library in-process. base64 is used for preview images.
- No new HTTP clients, sockets, eval/exec or hidden downloads.

## Verdict: clean but phones home (downloads the SHA-256-pinned tela release from github.com on install/update unless a local archive or trusted local tela binary is used). A static audit is not a guarantee.
