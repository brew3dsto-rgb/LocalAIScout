# Audit: alexeyvolkoff/ComfyUI-StrataRing v0.1.7 (2026-12-21)

Static diff audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo:** https://github.com/alexeyvolkoff/ComfyUI-StrataRing (HEAD `a0c7abb`, 2026-12-19 4:45 AM ET; `pyproject.toml` version 0.1.7)
- **Diff range:** `fa694dc` (v0.1.4, last audited) `..a0c7abb` (v0.1.5, v0.1.6, v0.1.7)
- **Licence:** Apache-2.0
- **Release binaries:** none for the node pack (Registry `node.zip`); a separate cloud container image is built by CI for hosted GPU templates

## Findings
- **Node changes:** v0.1.5 applies LoRAs to plain FP8 weights at cast time in the compute dtype instead of baking them back into FP8 (avoids double-rounding grain); v0.1.7 exposes `pin_mode` and `fp8_lora_mode` as optional node inputs instead of environment variables. Pure local PyTorch code.
- **New `deploy/` folder:** cloud provisioning scripts for rented Vast.ai / RunPod instances (`deploy/download_models.py` downloads from `huggingface.co`; `deploy/vast_provision.sh` can fetch an OnMyDisk connector package and print links to a hosted studio site). These are not imported by `__init__.py`, `nodes.py` or `ring_streamer.py`, and `.comfyignore` excludes `deploy/`, `tests/`, `.github/` and `assets/` from the Registry package.
- **Node code safety:** no network calls, URLs, `subprocess`, `eval`/`exec`, pickle loads or install hooks in the node files; no dependencies declared.

## Verdict: clean (node pack)
Install from the ComfyUI Registry package or a git clone, do not run anything under `deploy/`, and start ComfyUI offline with `unshare -rn` or `firejail --net=none`.
