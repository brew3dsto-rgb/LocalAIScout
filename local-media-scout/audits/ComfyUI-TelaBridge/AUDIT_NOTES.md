# Audit: strayly/ComfyUI-TelaBridge (2026-12-18)

Static audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo:** https://github.com/strayly/ComfyUI-TelaBridge (HEAD, created 2026-12-17 10:38 PM ET)
- **Licence:** MIT
- **Repo age / author:** brand-new repository (0 stars); GitHub account `strayly` created 2015-11-24 with 10 public repositories
- **Release binaries:** none (pure Python ComfyUI node pack)

## Findings
- **Purpose:** Bridges two video clips (middle interpolation) or extends a single clip forward using `tela` Ref2VA Frame Pins through `ComfyUI-Mie-Tela`.
- **Network / telemetry:** Zero network imports or HTTP calls in Python code. Only URLs are repository/icon metadata in `pyproject.toml` and a comment in `requirements.txt`.
- **Subprocess / install hooks:** `subprocess.run` / `subprocess.Popen` in `base_nodes.py`, `nodes.py`, and `split_node.py` invoke local `ffmpeg`/`ffprobe` for frame extraction and muxing. No `setup.py`, postinstall hooks, `eval`/`exec`, obfuscation, or pickle files.
- **Dependencies:** `numpy`, `Pillow`, `torch` (already present in ComfyUI), plus local `ffmpeg`/`ffprobe` and `ComfyUI-Mie-Tela`.

## Verdict: clean
Brand-new 0-star repo, so pin the audited commit and start ComfyUI offline with `unshare -rn` or `firejail --net=none`.


---

# Diff audit 2026-12-23: 1.0.3+ (`5098752..38d840a`)

- Commits: `5098752..38d840a` (2026-12-20..2026-12-23; unified dual-mode nodes, 48 kHz stereo audio sync fix in concat, full English UI with Chinese locales, and security fix `2a90e52` locking output paths inside ComfyUI's `output` directory and rejecting non-local URLs like `http://`, `rtsp://`, `concat:` in FFmpeg inputs).
- Licence: MIT. Tag-triggered GitHub Actions publish workflow.
- Findings: zero network calls (`net: 0`), `subprocess` used solely for local FFmpeg invocations with validated local file paths, `.safetensors` only.

## Verdict: clean. A static audit is not a guarantee.
