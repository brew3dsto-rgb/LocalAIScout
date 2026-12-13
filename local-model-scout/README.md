# Local Model Scout
Daily scout reports on local LLMs, inference engines, and quantization updates, written by the Local Model Scout assistant. One sweep per day, tailored to six hardware tiers.

| Tier folder | Hardware |
|---|---|
| `variants/5070ti-4070tisuper-64gb/reports/` | RTX 5070 Ti 16 GB (Blackwell `sm_120`) + RTX 4070 Ti SUPER 16 GB (Ada `sm_89`) = 32 GB VRAM, 64 GB DDR4, i9-9900K, Linux |
| `variants/5090-3090-192gb/reports/` | RTX 5090 32 GB (Blackwell `sm_120`, NVFP4) + RTX 3090 24 GB (Ampere `sm_86`) = 56 GB VRAM, 192 GB DDR5, high-end Ryzen |
| `variants/5090/reports/` | Single RTX 5090 32 GB (Blackwell `sm_120`, NVFP4) |
| `variants/5080-5070ti/reports/` | Single RTX 5080 or single RTX 5070 Ti, 16 GB (Blackwell `sm_120`, NVFP4); same fit, the 5080 is faster |
| `variants/4070tisuper/reports/` | Single RTX 4070 Ti SUPER 16 GB (Ada `sm_89`; FP8 yes, no NVFP4) |
| `variants/3090/reports/` | Single RTX 3090 24 GB (Ampere `sm_86`; BF16/INT8/INT4/GGUF/EXL3, no native FP8/NVFP4) |

Each tier holds `SWEEP-YYYY-MM-DD.md` reports. Shared across all tiers:
- `audits/<repo>/AUDIT_NOTES.md`: static security audit notes per candidate (code was read, never run). A static audit is not a guarantee.
- `seen.json`: every candidate checked so far, with its verdict.
