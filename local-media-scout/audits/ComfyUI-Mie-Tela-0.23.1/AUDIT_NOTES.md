# Audit: MieMieeeee/ComfyUI-Mie-Tela 0.23.1 (2026-12-18)

Static diff audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo:** https://github.com/MieMieeeee/ComfyUI-Mie-Tela (HEAD `4bb5513`, 2026-12-18 3:00 AM ET)
- **Diff range:** `1785c3e..4bb5513` (releases 0.22.1, 0.23.0, 0.23.1)
- **Licence:** No top-level LICENSE file in repository (delegates to `tela`, BSL 1.1)
- **Repo age / author:** created 2026-12-05, 188 stars, active maintainer
- **Release binaries:** none attached; downloads official `tela` release archives verified by SHA-256

## Findings
- **Changes:** Registers `tela` v0.5.24 capabilities (`spectral_speed`, `liteca`, `refvsr`, `ideogram_canvas`), adds Ref2VA RefMod options, TaoMate-RefVSR and Spectral Speed example workflows, and six workflow preview WebP images.
- **Network / install / code safety:** No new network endpoints, obfuscated code, `eval`/`exec`, or pickle files added in `1785c3e..4bb5513`.
- **Unchanged phones-home behaviour:** Downloads SHA-256-pinned `tela` release archives from `github.com/sfumato-ai/tela` and optional pinned FFmpeg on install/update.

## Verdict: clean but phones home
Pre-install the verified `tela` v0.5.24 binary and start ComfyUI offline with `unshare -rn` or `firejail --net=none`.
