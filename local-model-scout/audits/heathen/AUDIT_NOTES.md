# Static Security Audit — `Abaddollyon/heathen`

- **Repository:** https://github.com/Abaddollyon/heathen
- **Audited commit:** `c554f43d4f605ad047e2616c1c916f269e55641c` (2026-12-29 6:52 AM ET; release `v0.3.0`)
- **Latest release:** [`v0.3.0`](https://github.com/Abaddollyon/heathen/releases/tag/v0.3.0), published 2026-12-29 6:59 AM ET (America/New_York).
- **Licence:** AGPL-3.0-or-later
- **Method:** Read-only static inspection of a shallow git clone of `v0.3.0` and the changes since the previous sweep; no code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Network calls & telemetry:** Model and metadata downloads use Hugging Face; local checkpoints are supported. The reproduction helper can read a user-supplied URL, and an optional LLM judge can call a configured endpoint. The telemetry mentioned in the runtime is local gate statistics returned through `heathen serve`; no third-party analytics SDK was found.
- **Server:** `heathen serve` binds to the loopback interface unless reconfigured and leaves remote model code disabled unless explicitly enabled.
- **Install hooks & dependencies:** `pyproject.toml` uses `uv_build` with a committed `uv.lock` and a seven-day dependency cooldown for uv. Dependencies are mostly version ranges; `torch` and `torchvision` are unpinned. No custom `setup.py` install hooks.
- **Release workflow:** New checks verify the tag, package and wheel versions and checksums. An opt-in PyPI publishing job uses OIDC trusted publishing for tag pushes.
- **Subprocesses:** The new automated pipeline runs a fixed `nvidia-smi` query to read free GPU memory and writes its output bundles to local directories.
- **Obfuscation & binaries:** No obfuscated payloads, pickle weights, or prebuilt native binaries found in the git tree. Release assets are a pure-Python wheel, a source archive and `SHA256SUMS.txt`.
