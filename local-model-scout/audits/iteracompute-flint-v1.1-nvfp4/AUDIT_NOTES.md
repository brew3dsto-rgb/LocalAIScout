# Static Security Audit — `IteraCompute/flint-v1.1-NVFP4`

- **Repository:** https://huggingface.co/IteraCompute/flint-v1.1-NVFP4
- **Audited:** 2026-12-28 (read-only static inspection of full file manifest and all scripts under `sglang/`; no code executed). **A static audit is not a guarantee.**
- **Licence:** Apache 2.0

## Verdict: `clean`

## Findings
- **Weights:** 6 `.safetensors` shards (25.09 GB total, `compressed-tensors` NVFP4 W4A16). Zero pickle (`.pt`/`.pkl`) files or prebuilt binaries.
- **Scripts (`sglang/`):**
  - `sglang/install.sh` is an optional SGLang container helper that runs `pip install` against PyPI and `https://flashinfer.ai/whl/cu130`, verifies a SHA-256 checksum on a local kernel patch, and supports `PIP_NO_INDEX=1` for air-gapped hosts. Not needed for stock vLLM inference.
  - `sglang/serve_b300.sh`, `serve_h200.sh`, and `serve_node_8x.sh` are plain launch wrappers with no outbound network calls.
  - `sglang/example_client.py` and `sglang/example_tools.py` use the standard `openai` Python client pointed at `http://localhost:30000/v1`.
- **Obfuscation:** Zero `eval`, `exec`, base64 payloads, or telemetry found.
