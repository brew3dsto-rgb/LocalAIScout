# Audit: SC117/MiniCPM5-15B-A2.5B-abliterated-FIT-GGUF (2026-12-21)

Static metadata/file-list audit on an isolated box (weights not loaded). **A static audit is not a guarantee.**

- **Source:** https://huggingface.co/SC117/MiniCPM5-15B-A2.5B-abliterated-FIT-GGUF (created 2026-12-20 8:13 PM ET; about 6K downloads). X: https://x.com/Scorp1o_117/status/2134985543427780712
- **Licence:** Apache-2.0 (base openbmb/MiniCPM5-15B-A2.5B)
- **Files:** eight single-file GGUF quants (IQ2_XS 4.5 GB to Q8_0 15.93 GB), one imatrix GGUF (0.16 GB), `SHA256SUMS.txt`, README and TECHNICAL markdown (EN/ZH). No Python, scripts or pickle files.
- **Runtime:** llama.cpp b12847+ with MiniCPM5 MoE support (architecture `minicpm5_moe`); upstream llama.cpp merged a `minicpm5moe` spelling fix on 2026-12-21. The author's optional Plinth app was not audited and is not needed.

## Verdict: clean (weights only)
Check the file against `SHA256SUMS.txt` and run it in an existing local llama.cpp build offline (`unshare -rn` or `firejail --net=none`).
