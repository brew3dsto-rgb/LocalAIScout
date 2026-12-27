# ComfyUI-Mie-Tela 0.19.4 / 0.19.5: static diff audit 2026-12-16

- Repo: https://github.com/MieMieeeee/ComfyUI-Mie-Tela (MIT in pyproject.toml). Earlier audits: 0.14.0 (2026-12-11), 0.19.3 (2026-12-15).
- 0.19.4 (e46b464) 2026-12-15 11:25 PM ET: tela 0.5.22 support. 0.19.5 (b742d37) 2026-12-16 2:27 AM ET: Linux runtime recovery fix. Diff e305161..b742d37: 26 files, about 2,560 lines added (mostly an example workflow and tests).
- Method: static read of the diff. Nothing was installed or run.

## Findings
- New runtime_release.json lists tela v0.5.22 archives from github.com/sfumato-ai/tela/releases, each with a pinned SHA-256; install.py checks the hash before use and can install from a local offline archive.
- install.py loads the local NVIDIA driver library with ctypes only to read the driver CUDA version. Worker code uses ctypes to read preview frames from the tela library in-process. base64 is used for preview images.
- No new HTTP clients, sockets, eval/exec or hidden downloads.

## Verdict: clean but phones home (downloads the SHA-256-pinned tela release from github.com on install/update unless a local archive or trusted local tela binary is used). A static audit is not a guarantee.

## Diff Audit: 0.24.4 (a3477dc) -> 0.24.7 (d2436dd) (2026-12-20)

- **url**: https://github.com/MieMieeeee/ComfyUI-Mie-Tela/commit/d2436dd
- **verdict**: clean but phones home (unchanged from 0.24.4)
- **changes**: Adds `plato.py` (132 lines, local PyTorch Ridge/Procrustes affine projection for optional H3 Plato Keys with Qwen3-VL 2B/4B/8B donor encoders), `output_latent.py` + `js/output_latent.js` (direct `.latent` file loader from ComfyUI output with symlink and path-traversal guards), and workflow paste fixes. Zero new network endpoints, zero `eval`/`exec`, zero pickle files. Unchanged phones-home behaviour: downloads SHA-256-pinned `tela` archives from `github.com/sfumato-ai/tela` when `TELA_EXECUTABLE` is unset.


---

# Diff audit 2026-12-23: 0.25.0 (`d2436dd..fe821a5`)

- Commits: `d2436dd..fe821a5` (2026-12-22/23; `Release 0.25.0 with Tela 0.5.26 support`, PR #41 keeping Tela 0.5.26 opt-in, resident worker for H3 Image V2, selective VRAM handoff, cancellable runtime downloads).
- Licence: No `LICENSE` file in repo (unchanged from prior audits).
- Findings: `install.py` retains SHA-256 checksum verification against approved release hashes from `github.com/sfumato-ai/tela` when `TELA_EXECUTABLE` is unset (and optional SHA-256-pinned FFmpeg from `github.com/FFmpeg-Builds`). No new external domains, telemetry, or obfuscated code introduced. Setting `TELA_EXECUTABLE` to a local binary keeps runtime fully offline.

## Verdict: clean but phones home (SHA-256-pinned GitHub downloads of `tela` / optional FFmpeg when `TELA_EXECUTABLE` is unset). A static audit is not a guarantee.

---

# Diff audit 2026-12-24: 0.26.1 (`fe821a5..e436bfc`)

- Repo: https://github.com/MieMieeeee/ComfyUI-Mie-Tela (commit `e436bfc`, 2026-12-24)
- Scope: 50 files changed (+19,472 / -108 lines, mostly example workflows and unit tests). Adds `face_detection.py` (FaceFix detection & portrait workflows using standard Impact `BBOX_DETECTOR` inputs), `extend_node.py` (Tela `--extend` continuation anchors), `controlnet_node.py`, `tuning_node.py`, `runtime_tuning.py`, `h3_canvas.py`, and Ref2VA per-picture Size/Prompt Only controls.
- Licence: No `LICENSE` file in repo (unchanged from prior audits).
- Findings: `face_detection.py` contains zero network calls, zero bundled pickle weights, and zero hidden downloads. `install.py` only adds feature flags to `RUNTIME_FEATURES` for already-approved `tela` 0.5.19–0.5.26 binaries and retains SHA-256 checksum verification against `github.com/sfumato-ai/tela` releases when `TELA_EXECUTABLE` is unset. No telemetry, eval/exec, or obfuscation.

## Verdict: clean but phones home (SHA-256-pinned GitHub downloads of `tela` / optional FFmpeg when `TELA_EXECUTABLE` is unset). A static audit is not a guarantee.

---

# Diff audit 2026-12-27: 0.26.1 -> 0.28.3 (`e436bfc..8e226c8`)

- Repo: https://github.com/MieMieeeee/ComfyUI-Mie-Tela . Releases 0.27.0, 0.28.0, 0.28.1, 0.28.2 and 0.28.3 (latest commit 2026-12-27 3:30 AM ET). Licence: still no LICENSE file; pyproject says MIT in earlier audits.
- Size: 54 non-test files changed, about 12,200 lines added (mostly example workflows, locale strings and tests).
- Method: static read of the diff on an isolated box. Nothing was installed or run.

## Findings
- `runtime_release.json` adds tela v0.6.1 archives from github.com/sfumato-ai/tela/releases. Each Linux SHA-256 (cu128 `265fb605...`, cu134 `f98abb5f...`) matches the digest GitHub reports for the CI-built release asset.
- `install.py` adds optional mirror support: if the `GITHUB_ENDPOINT` environment variable (the same one ComfyUI-Manager uses) is set, it tries that mirror first and falls back to github.com; the archive SHA-256 is still checked either way. Rejects user:password in mirror URLs and hides mirror paths in logs. Unset by default.
- New `dub_node.py` (Tela Dub Video) only calls the local tela binary as a subprocess. New temporary files use `numpy.save(..., allow_pickle=False)`.
- No new HTTP clients beyond the existing urllib downloader, no telemetry or analytics, no eval/exec, no base64 blobs, no hardcoded IPs, no pickle weight files, no new dependencies.

## Verdict: clean but phones home (unchanged): downloads the SHA-256-pinned tela release from github.com (or a mirror you set in GITHUB_ENDPOINT) on install/update, unless a local archive or local tela binary is used. A static audit is not a guarantee.
