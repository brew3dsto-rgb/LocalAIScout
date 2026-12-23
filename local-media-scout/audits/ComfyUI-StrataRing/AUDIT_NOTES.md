# ComfyUI-StrataRing v0.1.2: static audit 2026-12-11

- Repo: https://github.com/alexeyvolkoff/ComfyUI-StrataRing (created 2026-12-08; HEAD 03d7044 v0.1.2, 2026-12-10 9:01 AM ET; 28 stars)
- Licence: Apache-2.0 (LICENSE file; GitHub reports NOASSERTION).
- Author: GitHub account created 2013, 17 public repos (local-AI and tooling projects). Second contributor: misutesu-desu (CI, packaging, fixes).
- Release binaries: none. Pure Python, no releases. CI workflow only lints and smoke-imports.
- What it does: streams a model's blocks from pinned host RAM through a 2-slot GPU ring buffer, so a full BF16 model bigger than VRAM can run. Supports H3 BF16 (40 GB) and quantized tensors (INT8, FP8, NVFP4, W4A8).
- Method: static read only. Nothing was installed or run.

## Findings
- Imports: torch, logging, gc, weakref, dataclasses, typing, and ctypes for libc malloc_trim. No requests, urllib, httpx, socket or download code.
- "telemetry" appears only in a comment about internal runtime state.
- No hardcoded URLs or IPs in code. No eval/exec/base64/subprocess. No install hooks, no dependencies declared. No binaries or weights.

## Verdict: clean. A static audit is not a guarantee.


---

# Diff audit 2026-12-23: v0.1.8 (`a0c7abb..f3bcd41`)

- Commit: `f3bcd41` (2026-12-23, `fix(lora): intercept downstream LoRA patches pre-load & add numeric __getattr__ (v0.1.8)`)
- Licence: Apache-2.0 (`LICENSE` file).
- Code diff: 4 files changed (`nodes.py`, `ring_streamer.py`, `pyproject.toml`, `tests/test_ring_parity.py`). Zero network calls, zero subprocess/exec/eval, zero new dependencies.

## Verdict: clean (node pack). A static audit is not a guarantee.
