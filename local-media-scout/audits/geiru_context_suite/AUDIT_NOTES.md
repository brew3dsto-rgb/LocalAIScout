# Audit: geiru_context_suite v1.1.40 (2026-12-14)

Static audit only: code was read on an isolated box, never run, built or installed. A static audit is not a guarantee.

- Repo: https://github.com/roycho87/geiru_context_suite (HEAD 58ebe78, 2026-12-13 2:12 AM ET, pyproject version 1.1.40)
- Licence: GPL-3.0.
- Repo age / author: created 2026-10-25 (about 7 weeks), about 230 stars, 223 commits: most authored through an AI coding assistant, the rest by the maintainer (roycho87). Active, single maintainer.
- Release binaries: none. Pure Python ComfyUI node pack plus web/*.js UI files.

## Findings
- Network: no outbound calls. aiohttp is used only to register local routes on ComfyUI's own server (/clown_chain/*, /geiru_clip_combiner/*, /geiru_window_director/*, /clown/saved_shot) for UI status, thumbnails and clip joining. clown_chain.py parses the request Host/Origin to refuse cross-site requests. URLs in the code are credit links to other node packs only. No telemetry, no hardcoded IPs.
- subprocess: one call, ffmpeg (list arguments, no shell) to join saved clips; output is forced inside ComfyUI's output folder.
- Pickle: torch.load is used only on its own saved context-window files, always with weights_only=True.
- eval/exec/base64/obfuscation: none.
- Install-time: pyproject.toml only, no build hooks, no setup.py/install.py, no auto-downloads. Needs ffmpeg on PATH for the clip combiner.

## Verdict: clean
