# OpenUncensored/Qwen4-35B-A3B-Uncensored-GGUF: checked 2026-12-13 (weights metadata only)

Static check only: Hugging Face file list and model card read; no weights were downloaded or loaded. A static audit is not a guarantee.

- Source: https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored-GGUF (created 2026-12-04, modified 2026-12-04, about 570 likes, about 6.7 million downloads, not gated, licence Apache-2.0 following Qwen/Qwen4-35B-A3B). Quantised from https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored (an abliterated, refusal-removed version of the official Qwen4-35B-A3B).
- Files: Q8_0 59.4 GB, Q6_K 51.0 GB, Q4_K_M 36.0 GB (imatrix-calibrated), vision encoder mmproj BF16 0.9 GB, optional MTP speculative-decoding heads. Only .gguf, README and .gitattributes: no .py files, no pickle.
- Card says: made with llama.cpp commit 59b7165 and ggml-org's published imatrix; refusals on 100 held-out harmful prompts 1 to 3 of 100; the 20B-parameter n-gram embedding table is read from disk on demand (Q4_K_M runs on a 32 GB Mac per the card). Context 1M tokens. The model's embedded chat template (about 11.7 KB) is a Jinja string rendered by llama.cpp; read it before use if you care.
- Author: new organisation (first model 2026-12-04) that also sells a hosted API for the same model; the repo itself is not needed for that. Unrelated to the earlier rejected re-uploads.
- Contrast: https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF is a much bigger mixed repo that ships Python files (encoding_qwen4.py, processing_qwen4.py, lock_nonple.py ...) next to the weights: not recommended (code inside a model repo).

## Verdict: clean (weights metadata only). Quality/behaviour of the abliterated model is the maintainer's claim, not verified here. A static audit is not a guarantee.
