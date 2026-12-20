# Audit: MieMieeeee/ComfyUI-Mie-Tela 0.24.4 (2026-12-19)

Static diff audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo:** https://github.com/MieMieeeee/ComfyUI-Mie-Tela (HEAD `a3477dc`, 2026-12-18 / 2026-12-19)
- **Diff range:** `4bb5513..a3477dc` (releases 0.23.2, 0.24.0, 0.24.1, 0.24.2, 0.24.3, 0.24.4)
- **Licence:** No top-level LICENSE file in repository (wraps `tela`, Business Source License 1.1)
- **Repo age / author:** Created 2026-12-05, active maintainer
- **Release binaries:** None attached; downloads official `tela` release archives verified by SHA-256 hashes pinned in `runtime_release.json`

## Findings
- **Changes:** Registers `tela` v0.5.25 in `runtime_release.json` with SHA-256 pins; adds RefMod creation, save, replay, and resume nodes (`create_refmod.py`, `refmod_replay.py`) with two-stage and save/resume example workflows; enables live previews for H3 Image V2; adds consistent Reference-to-Video with Audio (Ref2VA) audio tags in Replay and optional Ref2VA guide audio.
- **Network / install / code safety:** Zero new network endpoints, zero `eval`/`exec`, zero obfuscated code, and zero pickle weight files in `4bb5513..a3477dc`. Atomic staged directory copy with SHA-256 re-verification added in `install.py`.
- **Unchanged phones-home behaviour:** Downloads SHA-256-pinned `tela` release archives from `github.com/sfumato-ai/tela` (and optional pinned FFmpeg) on install/update when `TELA_EXECUTABLE` is not set.

## Verdict: clean but phones home
Pre-install the verified `tela` v0.5.25 binary, set `TELA_EXECUTABLE` to its local path, and start ComfyUI offline with `unshare -rn` or `firejail --net=none`.
