# Static Security Audit: LoyalAI/Loyal-Puli-1.5-30B-GGUF (`llama.cpp-puli-tq1g.patch`)

- **Date:** 2026-12-25 (America/New_York)
- **Target:** [LoyalAI/Loyal-Puli-1.5-30B-GGUF](https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B-GGUF) (`llama.cpp-puli-tq1g.patch`, 78,685 B, and 5 `.gguf` weight files)
- **Method:** Static inspection of the full unified diff (`llama.cpp-puli-tq1g.patch`) and repository file listing via HTTPS raw fetch (no code compiled or executed). **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
1. **Weights format:** Five `.gguf` files (`TQ1_G` 7.60 GB, `Q4_K_M` 16.94 GB, `Q5_K_M` 19.81 GB, `Q6_K` 22.87 GB, `Q8_0` 29.61 GB) — zero pickle (`.pt`/`.pkl`/`.bin`) weights and zero prebuilt binaries.
2. **Patch scope (`llama.cpp-puli-tq1g.patch`):** Touches 25 files inside `ggml/`, `gguf-py/gguf/constants.py`, `include/llama.h`, `src/llama-model*.{h,cpp}`, `src/models/muse-glimmer.cpp`, and `tests/` to implement the packed ternary `TQ1_G` quantization type and Hadamard/per-channel scaling graph ops. Static scan found zero network calls, zero telemetry/analytics, zero shell/process execution, and zero obfuscated blobs (the only URL in the diff is a code comment referencing an upstream `llama.cpp` PR).
3. **Hardware caveat:** The patch implements `TQ1_G` kernels for **CPU (`ggml-cpu`) and Apple Metal (`ggml-metal`) only — no `ggml-cuda` kernels**. On NVIDIA GPUs, use the standard stock-`llama.cpp` GGUFs (`Q4_K_M`–`Q8_0`) or the PyTorch+Triton `.st` runner in `LoyalAI/Loyal-Puli-1.5-30B`.
4. **Licence:** `No Anthropic License v1.0` (`LICENSE-NAL.txt`).

## Recommendation
Safe to use the standard GGUFs on stock `llama.cpp`, or apply `llama.cpp-puli-tq1g.patch` on `llama.cpp b13449` if CPU-only `TQ1_G` inference is desired.
