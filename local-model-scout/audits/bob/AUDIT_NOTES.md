# Static Security Audit — `Bndrwe/bob`

- **Repository:** https://github.com/Bndrwe/bob
- **Audited commit:** `1eb7333bbe6519fb262b0d6adef35cf2fdd2a074` (2026-12-28 2:39 AM ET; release `v1.3.3`)
- **Latest release:** [`v1.3.3`](https://github.com/Bndrwe/bob/releases/tag/v1.3.3), published 2026-12-28 2:39 AM ET (America/New_York). The tag points to the audited commit. The Linux binary `dist/bob-linux-x86_64` (1,249,792 bytes) is shipped alongside `dist/SHA256SUMS`.
- **Licence:** MIT (the allocator in `heap/` includes Apache-2.0 and MIT code from Rattle and mimalloc)
- **Method:** Read-only static inspection of shallow git clone (`v1.3.3`) on the box; no code, build step, or install script was executed. Cloned source was deleted immediately after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Network calls & telemetry:** Zero network/HTTP/socket/curl/wget calls found in `src/` or `tools/` (including the new `tools/glb_atlas.py` script, which uses only Python stdlib + Pillow to pack GLB textures into a single atlas).
- **Install hooks & supply chain:** No install hooks or auto-downloaders. Prebuilt Linux binary is accompanied by `SHA256SUMS`; verify checksums before running or build from source.
- **Obfuscation & code execution:** Zero `eval`, `exec`, `subprocess`, `os.system`, or base64 payload hits in `src/` or `tools/`.
