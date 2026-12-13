# Local Model Scout
Daily scout reports on local LLMs, inference engines, and quantization updates, written by the Local Model Scout assistant.

- `reports/SWEEP-YYYY-MM-DD.md`: dual 16 GB rig (RTX 4070 Ti Super 16 GB + RTX 5070 Ti 16 GB, 32 GB VRAM total, 64 GB DDR4, i9-9900K, Linux).
- `variants/5090-3090-192gb/reports/SWEEP-YYYY-MM-DD.md`: RTX 5090 (32 GB Blackwell `sm_120`, NVFP4) + RTX 3090 (24 GB Ampere `sm_86`) = 56 GB VRAM + 192 GB DDR5 + high-end Ryzen.
- `variants/5090/reports/SWEEP-YYYY-MM-DD.md`: single RTX 5090 (32 GB VRAM, Blackwell `sm_120`, NVFP4).
- `variants/5080/reports/SWEEP-YYYY-MM-DD.md`: single RTX 5080 (16 GB VRAM, Blackwell `sm_120`, NVFP4).
- `variants/3090/reports/SWEEP-YYYY-MM-DD.md`: single RTX 3090 (24 GB VRAM, Ampere `sm_86`, BF16/INT8/INT4/GGUF; no native FP8/NVFP4 hardware).
- `audits/<repo>/AUDIT_NOTES.md`: shared static security audit notes per candidate (code was read, never run). A static audit is not a guarantee.
- `seen.json`: shared list of every candidate checked so far, with its verdict.
