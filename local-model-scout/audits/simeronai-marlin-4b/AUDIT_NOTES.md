# Static Security Audit — `SimeronAI/Marlin-4B`

- **Repository:** https://huggingface.co/SimeronAI/Marlin-4B
- **Checked:** 2026-12-30 (America/New_York); repo created 2026-12-29 5:21 AM ET
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection on the box; nothing was downloaded beyond metadata and text files, and no code was executed. **A static audit is not a guarantee.**

## Findings
- **Files:** `model.safetensors` (8.41 GB BF16), `Marlin-4B-Q4_K_M.gguf` (2.74 GB), `Marlin-4B-IQ3_M.gguf` (2.20 GB), `config.json`, `generation_config.json`, `chat_template.jinja`, an Ollama `Modelfile`, eval-result YAML files, images and licence/readme.
- **No code:** no Python, shell scripts, pickle files or prebuilt executables. The card states the model keeps the stock `Qwen/Qwen3.5-4B` architecture, so no remote code is needed.
- **Caveat:** all benchmark and speed figures are the publisher's own.

## Verdict: `clean`
