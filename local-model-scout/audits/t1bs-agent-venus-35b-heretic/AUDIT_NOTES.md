# Static Security Audit — `T1BS/Agent-Venus-35BA3B-Heretic-max-GGUF`

- **Repository:** https://huggingface.co/T1BS/Agent-Venus-35BA3B-Heretic-max-GGUF
- **Audited:** 2026-12-28 (read-only static inspection of file manifest and `run-linux.sh`; no code executed). **A static audit is not a guarantee.**
- **Licence:** Apache 2.0

## Verdict: `clean`

## Findings
- **Weights:** 5 `.gguf` files (`Q4_K_M`, `Q6_K`, `Q8_0`, `BF16`, and `mmproj`). Zero pickle files or prebuilt binaries.
- **Helper script (`run-linux.sh`):** 28-line shell wrapper that checks for `llama-server` in `PATH` and invokes `exec llama-server -hf "$REPO" --hf-file "$QUANT" -c "$CONTEXT" --jinja --host "$HOST" --port "$PORT"`. No obfuscation, telemetry, or unexpected network calls. Skip the wrapper for offline first runs and pass local file paths with `--offline`.
