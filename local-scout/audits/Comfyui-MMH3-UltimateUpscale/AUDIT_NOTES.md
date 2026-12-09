# Audit: Comfyui-MMH3-UltimateUpscale

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/bbaudio-2025/Comfyui-MMH3-UltimateUpscale
- **version**: HEAD 2026-11-25
- **verdict**: clean
- **licence**: MIT
- **age**: created 2026-08-22, single author bbaudio-2025
- **ci**: registry publish only
- **notes**: Dependency of Motion Context Chain Upscale and a two-pass ComfyUI upscale workflow, with a ×2 latent upscale plus tiled refine (brief calls it PlagueKind MMH3UltimateUpscale; actual repo is bbaudio-2025). No network calls. Refuses .pth pickle checkpoints by design (comments warn torch.load weights_only=False is code-exec risk). No eval/exec.

Raw grep output: .scan_raw.txt (from ../scan.sh)
