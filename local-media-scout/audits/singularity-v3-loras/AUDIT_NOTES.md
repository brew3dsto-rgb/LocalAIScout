# Audit: Singularity V3 LoRA extracts (WAS and t8star) (2026-12-21)

Static metadata/file-list audit on an isolated box (weights not loaded). **A static audit is not a guarantee.**

## WAS/Minimax-h3_Singularity_v3_lora
- **Source:** https://huggingface.co/WAS/Minimax-h3_Singularity_v3_lora (created 2026-12-19 11:01 PM ET; about 1K downloads)
- **Licence:** MiniMax H3 Community License Agreement
- **Files:** five LoRA `.safetensors` files (r16 0.16 GB, r32 0.31 GB, r64 0.62 GB, blocks 0-24 0.29 GB, blocks 25-39 FL2VA 0.18 GB, refiner 0.02 GB), `LICENSE`, `NOTICE`, `README.md`, comparison images/video. No code, no pickle files.

## t8star/Minimax-h3_Singularity_V3_Loras
- **Source:** https://huggingface.co/t8star/Minimax-h3_Singularity_V3_Loras (created 2026-12-20 4:16 PM ET; 91 downloads)
- **Licence:** MiniMax H3 Community License Agreement (excludes EU, UK, Republic of Korea, USA)
- **Files:** `H3_Singularity_V3_Enhance_R32_BF16.safetensors` (0.31 GB), `H3_Singularity_V3_Ref2VA_R32-256_BF16.safetensors` (1.35 GB), `LICENSE`, `NOTICE`, `README.md`. No code, no pickle files.
- **Note:** community-extracted approximations, "only loading validation" so far per a daily roundup post.

## Verdict: clean (weights only)
Verify SHA-256 values where the README lists them, and load with the stock LoRA loader offline (`unshare -rn` or `firejail --net=none`).
