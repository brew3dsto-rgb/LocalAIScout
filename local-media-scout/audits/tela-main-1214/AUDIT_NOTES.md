# Audit: tela main at f399522 (unreleased, after v0.5.20) (2026-12-14)

Static audit only: code was read on an isolated box, never run, built or installed. A static audit is not a guarantee.

- Repo: https://github.com/sfumato-ai/tela (HEAD f399522, 2026-12-14 7:23 AM ET). Diff reviewed: v0.5.20..f399522, 252 files, about 24.8k lines added.
- Licence: Business Source License 1.1 (BSL), unchanged.
- Author history: same core maintainers as earlier audited releases (sfumato-ai org); repo created 2026-11-29.
- Release binaries: none yet for these changes. Tagged releases are built by GitHub Actions (.github/workflows/release.yml) with SHA256SUMS; until v0.5.21+ ships, using this requires a source build.

## What changed
- --extend: video + audio continuation from an existing clip (first video-extend support).
- --guidance / --slg: composable guidance options.
- --dub: video-to-audio dubbing of an existing clip.
- Unpruned Comfy-Org H3 checkpoints load (rank-8 AdaLN projection at load time).
- New comfyui/ folder: 8 ComfyUI nodes that call a running tela serve process, plus /v1/refmods and inpaint-mask support in tela serve.
- sm_75 (Turing) promoted to tested; many register-spill and kernel fixes.

## Findings
- NEW network path (commit 06f8cbe, native/src/core/fetch.cpp): any model flag now accepts https://huggingface.co/..., hf://... or https://civitai.com/... URLs and downloads them with the system curl binary (https only, redirects https only, host allow-list for huggingface.co / civitai hosts, filename traversal checks). It reads HF_TOKEN / HUGGING_FACE_HUB_TOKEN / CIVITAI_TOKEN from the environment and sends them as a Bearer header to that host only. It only contacts the network when you pass a URL; local file paths never trigger it. --offline or TELA_OFFLINE=1 blocks remote downloads.
- ComfyUI nodes (comfyui/tela_nodes.py): stdlib urllib only, talk to the tela serve URL you configure (loopback by default, proxies bypassed for loopback). base64 is used only to encode images/audio as data URIs for that request. subprocess calls are ffprobe/ffmpeg with list arguments to read input video.
- CI files download build tools (ccache release, apt packages) inside GitHub Actions only; not part of the installed program.
- No telemetry/analytics, no eval/exec, no obfuscated blobs found in the diff.

## Verdict: clean but phones home
Contacts huggingface.co or civitai.com only when a model flag is given a URL, to download that model. Keep it fully offline with TELA_OFFLINE=1 plus a network namespace.
