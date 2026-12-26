# Static Security Audit — matlowai/ComfyUI-MAINodes (v1.2.17)

- **Repository:** https://github.com/matlowai/ComfyUI-MAINodes (HEAD pushed 2026-12-22, version `1.2.17`)
- **Author / Repo age:** User `matlowai` (created 2023-11-26, 41 public repos); repo created 2026-08-08 (~276 stars).
- **Licence:** GNU General Public License v3.0 (GPL-3.0).
- **Release binaries:** Source-only ComfyUI custom node pack (published via Comfy Registry workflow; no compiled binaries).
- **Dependencies & install scripts:** `pyproject.toml` declares a single dependency: `cryptography>=42` (unpinned lower bound, used only for the optional local Snap vault). No `setup.py` or `install.py` post-install hooks.
- **Network calls:** Zero external network calls, zero telemetry, zero hidden model auto-downloads. All HTTP/WebSocket calls in `snap_bridge.py`, `flow/llm.py`, and `tools/label_ab/run_label_ab.py` target user-configured or loopback (`127.0.0.1`) endpoints.
- **Local subprocesses / caveat:** The optional "Snap" studio subsystem (`snap_bridge.py`) can invoke local `ffmpeg`, spawn a local `127.0.0.1` embedder subprocess (`tools/snap_embedder.py`), connect to a local Chrome DevTools port on `127.0.0.1`, and run a bundled local helper shell script when Snap mode is actively used. The core diffusion nodes (Motion Lab de-roping, Dials, Contact-Sheet, E8/E2M1 loader) do not use Snap.
- **Obfuscation / eval / pickle:** Zero obfuscated code. Production node files strictly enforce `.safetensors`-only loading with unit tests asserting zero `torch.load` and zero `pickle` imports (`test_h3_accel.py`, `test_e8_e2m1_comfy_node.py`). Vendored `mp4-muxer.min.js` and `webm-muxer.min.js` under `web/vendor/` are standard minified JS muxers.
- **Verdict:** `clean` (zero external network calls; note the local-only subprocess/loopback surface of the optional Snap subsystem).
- **Note:** Code was statically inspected on an isolated box and never executed. A static audit is not a guarantee. Start offline first (`firejail --net=none` or `unshare -rn`).
