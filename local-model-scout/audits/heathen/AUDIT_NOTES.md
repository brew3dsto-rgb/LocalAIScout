# Static Security Audit — `Abaddollyon/heathen`

- **Repository:** https://github.com/Abaddollyon/heathen
- **Audited commit:** `2bfd4c0093dd30fab50a214cb38b696c912f0372` (2026-12-28 6:28 AM ET; release `v0.2.0`)
- **Latest release:** [`v0.2.0`](https://github.com/Abaddollyon/heathen/releases/tag/v0.2.0), published 2026-12-28 6:30 AM ET (America/New_York) (following `v0.1.0` on 2026-12-27 6:29 PM ET).
- **Licence:** AGPL-3.0-or-later
- **Method:** Read-only static inspection of shallow git clone (`v0.2.0`) on the box; no code or install script was executed. Cloned source was deleted immediately after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Network calls & telemetry:** Static grep across `src/` found no telemetry SDKs, analytics endpoints, raw sockets, or unexpected outbound HTTP calls (standard `huggingface-hub` / `datasets` / `transformers` library usage only; supports offline use with local checkpoints).
- **Install hooks & dependencies:** Standard `pyproject.toml` using `uv_build` backend with a committed `uv.lock` file and a single console entry point (`heathen = "heathen.main:main"`). No `setup.py` custom install hooks.
- **Obfuscation & binaries:** Zero `eval`, `exec`, base64 blobs, pickle weights, or prebuilt native binaries (`.so`/`.whl`/`.exe`) in the repository.
