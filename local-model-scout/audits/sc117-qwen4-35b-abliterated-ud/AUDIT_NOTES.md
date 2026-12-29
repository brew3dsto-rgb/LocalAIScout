# Static Security Audit — `SC117/Qwen4-35B-A3B-abliterated-UD-GGUF`

- **Repository:** https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF (revision `bcecd41730a26cb047d276ed1597d60eeeff0214`)
- **Audited:** 2026-12-29
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of pinned copies of the small documentation, metadata and script files, plus the full file manifest. Large weight files and images were checked by manifest only. No code or install script was executed; downloaded copies were deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** Model and LoRA weights are GGUF. Nine legacy `mtp_patch/*.bin` files are custom binary delta patches for older builds, according to the card; they are not needed with the current weights. The binary patch contents themselves were not downloaded.
- **Optional helper script:** `mtp_patch/apply_mtp_patch.py` uses only the Python standard library, parses local patch records, and verifies SHA-256 before and after writing. No third-party or unpinned dependencies.
- **Network, telemetry and installs:** No network calls, telemetry, install hooks, or install scripts found.
- **Obfuscation and binaries:** No dynamic execution, encoded executable blobs, pickle loading, or prebuilt executables found.
- **Loading:** Load the GGUF files directly with `llama.cpp`; no `trust_remote_code` is required.
