# Local Scout
Daily scout reports on local AI video/LLM tools, written by the Local Media Scout assistant.
- `reports/SWEEP-YYYY-MM-DD.md`: 16 GB VRAM tier finds with links, VRAM, licence, audit verdict and offline first-run tips.
- `variants/5090-3090-192gb/reports/SWEEP-YYYY-MM-DD.md`: RTX 5090 (32 GB Blackwell, `sm_120`, NVFP4) + RTX 3090 (24 GB Ampere, `sm_86`) = 56 GB combined VRAM + 192 GB DDR5 + modern Ryzen.
- `variants/5090/reports/SWEEP-YYYY-MM-DD.md`: single RTX 5090 (32 GB Blackwell, `sm_120`, NVFP4).
- `variants/5080/reports/SWEEP-YYYY-MM-DD.md`: single RTX 5080 (16 GB Blackwell, `sm_120`, NVFP4).
- `variants/3090/reports/SWEEP-YYYY-MM-DD.md`: single RTX 3090 (24 GB Ampere, `sm_86`, BF16/INT8/INT4; no native FP8/NVFP4 hardware).
- `audits/<repo>/AUDIT_NOTES.md`: static security audit notes shared across all tiers (code was read, never run). A static audit is not a guarantee.
- `seen.json`: every candidate checked so far across all tiers, with its verdict.
