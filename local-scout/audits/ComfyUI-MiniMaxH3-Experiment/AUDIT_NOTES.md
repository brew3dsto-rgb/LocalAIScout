# Audit: ComfyUI-MiniMaxH3-Experiment (Kentskooking)
Date: 2026-12-09 (static, nothing run). HEAD 61cc5c5 (2026-12-08 17:11 -0600).
Repo: https://github.com/Kentskooking/ComfyUI-MiniMaxH3-Experiment  created 2026-11-01, 8 stars, MIT.
Author: kentskooking, GitHub account since 2023-11, 8 public repos (ComfyUI-BridgeLab, kentskooking-nodes, face-video-handoff...).
Release binaries: none (pure Python + JS). CI (automated build): only a Comfy registry publish action (pinned commit SHA).
Install hooks: none (pyproject metadata only, no setup.py/install.py/prestartup).
Dependencies: numpy, scipy, Pillow>=10.1.0 (real packages; uses ComfyUI's torch).
Network: none in Python. Web JS only calls the local ComfyUI api.apiURL('/view') to show previews. No hardcoded URLs or IPs.
eval/exec/base64/obfuscation: none (subprocess only in a test file). No torch.load or pickle; no weights shipped; no auto-downloads.
File writes: a temp file in selective_lora_export.py (removed after use), segment sidecars in ComfyUI output.
Verdict: clean.
