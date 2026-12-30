# Static Security Audit — `mudler/Qwen4-35B-A3B-APEX-v3-GGUF`

- **Repository:** https://huggingface.co/mudler/Qwen4-35B-A3B-APEX-v3-GGUF (method: https://github.com/localai-org/apex-quant)
- **Checked:** 2026-12-30 (America/New_York); repo created 2026-12-30 4:22 AM ET
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection on the box; nothing was downloaded beyond metadata and text files, and no code was executed. **A static audit is not a guarantee.**

## Findings
- **Files:** four `.gguf` weights (Mini 27.22 GB, Compact 29.51 GB, Balanced 32.79 GB, Quality 36.03 GB) with SHA-256 sums in the card, one imatrix GGUF (0.39 GB), PNG charts, README and `.gitattributes`.
- **No code:** no Python, scripts, pickle files or binaries. The card states the files use stock llama.cpp block types.
- **Caveat:** quality comparisons are the publisher's KLD measurements against BF16; there are no task evals or speed benchmarks.

## Verdict: `clean`
