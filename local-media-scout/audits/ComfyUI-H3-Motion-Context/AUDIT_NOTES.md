# Audit: ComfyUI-H3-Motion-Context

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context
- **version**: v0.9.2 (a2bc959, 2026-12-06)
- **verdict**: clean
- **licence**: GPL-3.0
- **age**: created 2026-08-06, 26 commits, 2 authors (NikoDemon80 + 1 PR (pull request) contributor), ~1.5k stars
- **ci**: none (no binaries)
- **notes**: Network: none outbound. aiohttp used only to register local ComfyUI routes under /h3_motion_context/* with a CSRF (cross-site request forgery) guard (csrf_guard.py; the evil.example URLs are in its tests/docstrings). web/h3_badge.js has a 148 KB line = an inline base64 JPEG badge (verified data:image/jpeg). exec() only in tests/. No install hooks, no requirements. Chain Upscale requires bbaudio-2025/Comfyui-MMH3-UltimateUpscale (also audited, clean) and minimax_h3_latent_upscaler_3d safetensors. Requires ComfyUI >= 0.34.0.

Raw grep output: .scan_raw.txt (from ../scan.sh)
