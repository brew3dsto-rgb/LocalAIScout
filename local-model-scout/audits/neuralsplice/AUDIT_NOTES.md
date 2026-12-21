# joshuaswarren/neuralsplice v1.1.0 (2bf2c68, 2026-12-21) static audit

Static audit only: code was read on the box, never run. A static audit is not a guarantee.

**Verdict: clean** (build native Zig/Rust components from source on Linux; release assets include uninspected prebuilt Windows binaries)

## Scope read
Shallow clone (`--depth 1`) with git hooks disabled (`-c core.hooksPath=/dev/null`) at commit `2bf2c6821dbc60d9f059f7af0baca1c3867b2b19` (`v1.1.0`). Inspected all `pyproject.toml` manifests (`composer/`, `oecp/`, `layer-splice/`), packaging/scripts layout, binary/pickle scan, and targeted greps across `composer/src`, `oecp`, `spec-fabric`, `layer-splice`, `xkv-bridge`, `scripts`, and `packaging` for outbound URLs, HTTP clients, `eval`/`exec`, `pickle`/`torch.load`, base64 decoding, shell downloads, and telemetry/analytics SDKs. Cloned source deleted afterward.

## Checks
- **Dependencies / install hooks:** All three Python packages (`neuralsplice`, `oecp`, `layersplice`) declare `dependencies = []` (Python 3.11+ standard library only; `pytest` / `numpy` are optional test deps). No `setup.py`, no `install.py`, no auto-update scripts, and no `curl | sh` execution (`recommend.py` and `onboard.py` only print human-readable install instructions).
- **Prebuilt binaries / pickle in the repo:** Zero `.exe`, `.dll`, `.so`, `.dylib`, `.whl`, `.pkl`, or `.pt` files in the git tree. Three small `.bin` files under `layer-splice/` (`promoted.bin` 3 KB, `promoted-qwen3-32b.bin` 3 KB, `temporal.bin` 2.1 MB) are SPLM/ANE data blobs, not executables or pickles. GitHub release `v1.1.0` attaches prebuilt Windows binaries (`splice-engine-door.exe`, `neuralsplice-windows-x86_64.zip`) with `SHA256SUMS`; those release binaries were not inspected — build `splice-core` (Zig) and `bare-worker` (Rust) from source on Linux.
- **Network at run time:** `urllib.request` / `http.client` calls in `router.py`, `discovery.py`, `recommend.py`, and `service.py` talk only to configured local inference engine endpoints (`127.0.0.1` or user-specified host/port) for `/v1/health`, `/v1/models`, and routing. `composer/src/hccomposer/drafters.py` defines `HUB = "https://huggingface.co/api/models"` for explicit drafter discovery when invoked. No silent outbound fetches on startup.
- **Telemetry / analytics:** None. `telemetry` symbols in `layer-splice/native/splice-core/` refer strictly to local shared-memory inference/parity metrics, not remote reporting.
- **Obfuscation:** No dynamic `eval()`/`exec()` on strings (`eval` matches are MLX `mx.eval()` / ggml tensor evaluation), no base64 payload decoding, no `pickle` or `torch.load`.
