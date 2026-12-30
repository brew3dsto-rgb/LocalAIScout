# Static Security Audit — `openbmb/MiniCPM-o-5_5-gguf`

- **Repository:** https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf (base: https://huggingface.co/openbmb/MiniCPM-o-5_5)
- **Checked:** 2026-12-30 (America/New_York); repo created 2026-12-28 12:08 AM ET
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection on the box; nothing was downloaded beyond metadata and text files, and no code was executed. **A static audit is not a guarantee.**

## Findings
- **Files:** only `.gguf` weights (LLM `mix_q3gud_im` 15.50 GB, `Q4_K_M` 21.17 GB, `Q8_0` 36.90 GB, BF16 in two shards 69.38 GB; LCO-prefixed copies of the same sizes; vision 1.11 GB, audio 0.63 GB, TTS 0.84 GB and token2wav GGUFs), plus `README.md` / `README_zh.md` and `.gitattributes`.
- **No code:** no Python, shell scripts, pickle (`.pt`/`.pkl`/`.bin`) files or prebuilt executables in this repository.
- **Note:** the BF16 base repository's Transformers path requires `trust_remote_code=True`; that custom code was not audited and is not needed for GGUF use. Full-duplex speech relies on OpenBMB's separate `llama.cpp-omni` fork, which was not audited.

## Verdict: `clean`
