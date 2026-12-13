# Audit: MiniMax-H3-Flow-Aligned-Regenerate

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/xmarre/MiniMax-H3-Flow-Aligned-Regenerate
- **version**: v0.3.14 (2026-10-17; HEAD 2026-10-21)
- **verdict**: clean
- **licence**: Apache-2.0
- **age**: created 2026-09-03, 110 commits, 2 authors
- **ci**: none
- **notes**: Not new this week (found via GitHub search for two-pass ×2 latent-upscale tools). No network: "telemetry" hits are internal metrics dicts. exec/compile only in tests. torch.load weights_only=True only in tools/tests. Needs companion packs xmarre/ComfyUI-VDN-H3-Plus, ComfyUI-Sol-H3, H3 Continuum-Plus (NOT audited) and, for INT8 (8-bit integer) fused MLP (multi-layer perceptron), a ComfyUI Patcher PR (pull request) overlay.

Raw grep output: .scan_raw.txt (from ../scan.sh)
