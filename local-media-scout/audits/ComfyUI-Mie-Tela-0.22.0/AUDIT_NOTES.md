# ComfyUI-Mie-Tela 0.20.1 to 0.22.0: static diff audit 2026-12-17

- Repo: https://github.com/MieMieeeee/ComfyUI-Mie-Tela (MIT in pyproject.toml). Earlier audits: 0.14.0, 0.19.3, 0.19.5 (b742d37).
- 0.20.1 2026-12-16 8:22 AM ET, 0.21.0 (5799ce9) 2026-12-17 12:44 AM ET (tela 0.5.23 + Spectral Settings node), 0.22.0 (1785c3e) 2026-12-17 4:34 AM ET (structured controls, saved-workflow compatibility, FFmpeg tool installer). Diff b742d37..1785c3e: 80 files, about 22,900 lines added (mostly example workflows and tests).
- Also new: Ideogram 4.6, Viggle Remake, FastH3 Omni and RelayVSR/SeedVR2 upscaler nodes that drive the local tela binary.
- Method: static read of the diff. Nothing was installed or run.

## Findings
- runtime_release.json now pins tela v0.5.23 archives from github.com/sfumato-ai/tela/releases with SHA-256 hashes (same mechanism as before).
- New media_tools.py: an "Install FFmpeg" action downloads one pinned FFmpeg build (n8.1.3, autobuild-2026-11-30-12-45) from github.com/FFmpeg-Builds/FFmpeg-Builds (long-standing public FFmpeg build repo, created 2020), checks a pinned size and SHA-256, and installs ffmpeg/ffprobe inside the node folder only. Runs only when the user presses the button; "Import FFmpeg..." takes a local archive instead.
- New on-prompt handler rewrites old saved workflows' node inputs to the new structured controls (local, no network).
- subprocess use: running the local tela binary and `ffmpeg -version` probes. No new HTTP clients, sockets, eval/exec, base64 payloads or pickle weights. Test scripts talk to a local ComfyUI on 127.0.0.1 only.

## Verdict: clean but phones home (SHA-256-pinned tela release from github.com on install/update; optional user-triggered pinned FFmpeg download from github.com). A static audit is not a guarantee.
