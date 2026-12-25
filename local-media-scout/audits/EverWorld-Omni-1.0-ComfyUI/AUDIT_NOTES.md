# Static Security Audit: EverWorld/EverWorld-Omni-1.0-ComfyUI (Weights Only)

- **Audited:** 2026-12-25
- **HuggingFace:** https://huggingface.co/EverWorld/EverWorld-Omni-1.0-ComfyUI (lastModified 2026-12-25)
- **GitHub (docs/SDK):** https://github.com/everworld-games/EverWorld-Omni (created 2026-12-21; Apache-2.0)
- **Licence:** MiniMax-H3 Community License Agreement for weights (model card notes Applicable Territory excludes EU, UK, Republic of Korea, and USA; verify eligibility before downloading).
- **Weights format:** All six checkpoints are `.safetensors` with published `SHA256SUMS` (`bf16` 61.73 GiB, `fp8_scaled` 31.67 GiB, `int8_convrot` 31.70 GiB, in Base and 6-step Turbo). No pickle (`.pt`/`.ckpt`/`.bin`) weights.
- **Custom code required:** None for ComfyUI — runs on stock ComfyUI MiniMax-H3 nodes (`MiniMaxH3ReferenceToVideo`, `MiniMaxH3AddGuide`) via standard JSON workflows.
- **Verdict:** **clean (weights only)**
- **Note:** A static audit is not a guarantee. Verify `SHA256SUMS` and start offline first with `firejail --net=none` or `unshare -rn`.
