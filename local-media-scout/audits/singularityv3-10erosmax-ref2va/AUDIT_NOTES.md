# Audit: OliviaRossi/Minimax-H3-SingularityV3-x-10ErosMax-Ref2VA (2026-12-21)

Static metadata/file-list audit on an isolated box (weights not loaded). **A static audit is not a guarantee.**

- **Source:** https://huggingface.co/OliviaRossi/Minimax-H3-SingularityV3-x-10ErosMax-Ref2VA (created 2026-12-19 5:22 PM ET, updated 2026-12-20 12:05 PM ET; about 30K downloads). X: https://x.com/SD_Tutorial/status/2134926046730580392 (2026-12-21 3:16 AM ET)
- **Licence:** MiniMax H3 Community License Agreement (`license: other`)
- **Files:** four `.safetensors` checkpoints (pruned BF16 40.31 GB and pruned INT8 ConvRot 21.05 GB, each in a base and a TurboFusion 8-step baked variant), `README.md`, `merge_report.json`, `turbofusion8s_bake_report.json`, `sample.mp4`
- **Code:** none. No Python, scripts, pickle (`.pt`/`.ckpt`/`.bin`) files or archives.
- **Author history:** same uploader as the earlier Sulphur3-10ErosMax-SingularityV2-TriPrism merge (audited clean, weights metadata only, 2026-12-05).

## Verdict: clean (weights only)
Download the INT8 ConvRot `.safetensors` file, check its SHA-256 against the README, and load it with the stock ComfyUI diffusion-model loader offline (`unshare -rn` or `firejail --net=none`).
