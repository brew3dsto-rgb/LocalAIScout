# Audit notes: joshuaswarren/SelfForge-35B (Hugging Face weights repo)

Date: 2026-12-15. Method: file listing and model card read through the public Hugging Face API. Nothing was downloaded or run. A static audit is not a guarantee.

- Repo: https://huggingface.co/joshuaswarren/SelfForge-35B (created 2026-12-14 12:45 AM ET), Apache-2.0.
- Files: GGUF (Q4_K_M 36.1 GB, IQ2_S about 23 GB), adapter_model.safetensors (888.6 MB LoRA), adapter_config.json, tokenizer.json, tokenizer_config.json, chat_template.jinja, README.md, .gitattributes.
- No Python files, no pickle formats (.pt/.pkl/.bin/.npy), no executables or archives.
- The chat template should be the stock Qwen4 template (the card says so); diff it against Qwen/Qwen4-35B-A3B before use, as with any community upload.
- Benchmarks on the card are the author's own and unverified.

Verdict: clean (weights format only; model behaviour not evaluated).
