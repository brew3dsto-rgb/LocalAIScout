# Static Security Audit — `IntrinsicBitsResearch/QuantFirefly` EXL3 Checkpoints

- **Repositories:**
  - https://huggingface.co/IntrinsicBitsResearch/QuantFirefly-Q122T-Qwen3.5-122B-A10B-EXL3-2.500
  - https://huggingface.co/IntrinsicBitsResearch/QuantFirefly-Q80-Qwen3-Next-80B-A3B-Instruct-EXL3-2.000
- **Audited:** 2026-12-28 (read-only static inspection of file manifests and `release/demo.py`; no code executed). **A static audit is not a guarantee.**
- **Licence:** Apache 2.0

## Verdict: `clean`

## Findings
- **Weights:** Pure `.safetensors` shards (6 shards / 42.04 GB for `Q122T`; 3 shards / 20.88 GB for `Q80`). Zero pickle files or prebuilt binaries.
- **Script (`release/demo.py` in `Q122T`):** 112-line local inference example that verifies `SHA256SUMS` with `hashlib.file_digest` and loads the checkpoint directly via standard `exllamav3` (`Cache`, `Config`, `Generator`, `Model`, `Tokenizer`). Zero network calls, obfuscation, or telemetry.
