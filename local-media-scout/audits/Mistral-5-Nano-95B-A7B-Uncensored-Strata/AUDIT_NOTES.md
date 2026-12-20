# Audit: alesha-pro/Mistral-5-Nano-95B-A7B-Uncensored-Strata (2026-12-18)

Static weights-repository metadata audit on an isolated box (no code or weights executed). **A static audit is not a guarantee.**

- **Weights repo:** https://huggingface.co/alesha-pro/Mistral-5-Nano-95B-A7B-Uncensored-Strata (uploaded 2026-12-18 7:03 AM ET)
- **Licence:** Mistral 5 Ecosystem Open-Weight License (modified MIT, attribution required)
- **Files:** 4 `safetensors` shards totalling 58.96 GB (`consolidated-00001-of-00004.safetensors` through `00004`), `consolidated.safetensors.index.json`, `params.json`, `mistral5-nano-cvec-uncensored.ncb` (control vector), and `SHA256SUMS`.

## Findings
- **Format safety:** Model weights are `safetensors` (no pickle `.pt`/`.ckpt`/`.bin` files) and ship with a `SHA256SUMS` checksum file.
- **Scope note:** Only the Hugging Face weights repository metadata was audited; the linked `alesha-pro/Strata` engine fork was not audited in this sweep.

## Verdict: clean (weights metadata only)
Verify downloaded shards against `SHA256SUMS`, and run your inference server offline with `unshare -rn` or `firejail --net=none`.
