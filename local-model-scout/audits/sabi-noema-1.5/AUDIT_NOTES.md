# Static audit: Sabi-Noema-1.5 (sabicap/sabi-noema-1.5 and sabicap/sabi-noema-1.5-GGUF)

Date: 2026-12-17
Verdict: **clean** (static read only; nothing was executed. A static audit is not a guarantee.)

## What was read
Every non-weight file in both Hugging Face repos at their 2026-12-16 revisions:
- `vllm-loopres/` plugin (pyproject.toml plus 8 Python modules: plugin, config, model, loopres_router, lora_linear, gdn_slot, eos_guard, triton_loopres)
- `patches/llama_cpp_loopres.patch` (1,113 lines; identical to the copy in the GGUF repo) and `patches/sglang_loopres.patch`
- `scripts/setup_loopres.sh` (vLLM/SGLang) and `setup_llamacpp.sh` (GGUF repo)
- config.json, tokenizer_config.json, generation_config.json, processor_config.json, chat_template.jinja, loopres_adapter/adapter_config.json, SHA256SUMS
- tokenizer.json (20 MB) was only grepped, not read in full

## Findings
- **Network:** no outbound calls in the plugin or patches. The setup scripts `git clone` upstream llama.cpp / SGLang from GitHub and then only call the local server's `/health`, `/v1/models` and `/v1/chat/completions` on 127.0.0.1 for a smoke test. No telemetry or analytics.
- **Install hooks:** `vllm-loopres` uses plain setuptools with one dependency (`safetensors>=0.4.0`) and registers vLLM entry points (a general plugin and a logits processor). No custom setup.py, no post-install code. The vLLM setup script installs it with `--no-deps` first and falls back to a normal `pip install`.
- **Obfuscation:** no eval/exec, base64, marshal, compiled .pyc or encoded blobs.
- **Weights:** safetensors (BF16 shards and a small FP32 router adapter) and GGUF only. No pickle (.pt/.pkl/.bin) files.
- **Prebuilt binaries:** none.
- **Patches:** the llama.cpp patch touches only model/arch/KV-cache/recurrent-memory code, GGUF constants and the converter to add the second LoopRes pass. It pins llama.cpp to commit cbe28bb3c (2026-10-12), so the patched build lacks later upstream fixes. The SGLang patch pins commit a9c1efc and adds a LoopRes model file.
- **Notes:** the vLLM and SGLang commands in the model card pass `--trust-remote-code`, but config.json has no `auto_map`, so no repo code is pulled in that way. `vllm serve` and `sglang serve` bind all interfaces by default; add `--host 127.0.0.1`.
- Third-party re-quantizations (other accounts' GGUF/MLX uploads) were not audited and may not preserve the 23 FP32 router tensors.

Cloned files were deleted after review.
