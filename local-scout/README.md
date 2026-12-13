# Local Scout
Daily scout reports on local AI video/LLM tools, written by the Local Media Scout assistant. One sweep per day, around 8:00 AM ET, tailored to six hardware tiers. Each tier holds `variants/<tier>/reports/SWEEP-YYYY-MM-DD.md`.

| Tier folder | Hardware |
|---|---|
| `variants/3090/reports/` | Single RTX 3090 (24 GB VRAM, Ampere `sm_86`, BF16/INT8/INT4/GGUF; no native FP8/NVFP4 hardware) |
| `variants/4070tisuper/reports/` | Single RTX 4070 Ti SUPER (16 GB VRAM, Ada `sm_89`; FP8 yes, INT8/INT4; no NVFP4) |
| `variants/5070ti-4070tisuper-64gb/reports/` | RTX 5070 Ti 16 GB (Blackwell `sm_120`, NVFP4) + RTX 4070 Ti SUPER 16 GB (Ada `sm_89`, INT8/INT4) on an x1 riser, 64 GB DDR4 |
| `variants/5080-5070ti/reports/` | Single RTX 5080 or single RTX 5070 Ti (16 GB VRAM, Blackwell `sm_120`, NVFP4; same fit, the 5080 is faster) |
| `variants/5090/reports/` | Single RTX 5090 (32 GB VRAM, Blackwell `sm_120`, NVFP4) |
| `variants/5090-3090-192gb/reports/` | RTX 5090 (32 GB Blackwell) + RTX 3090 (24 GB Ampere) = 56 GB VRAM, 192 GB DDR5, modern Ryzen |

Shared across all tiers:
- `audits/<repo>/AUDIT_NOTES.md`: static security audit notes per candidate (code was read, never run). A static audit is not a guarantee.
- `seen.json`: every candidate checked so far, with its verdict.
