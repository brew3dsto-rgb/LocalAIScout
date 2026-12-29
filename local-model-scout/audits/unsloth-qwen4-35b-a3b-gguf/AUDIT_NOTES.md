# Static Security Audit — `unsloth/Qwen4-35B-A3B-GGUF`

- **Repository:** https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF (revision `e1bd2361e113c6445bcacb4f1f9c8b99e46a2dda`)
- **Audited:** 2026-12-29
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of pinned copies of the small documentation, metadata and script files, plus the full file manifest. Large weight files and images were checked by manifest only. No code or install script was executed; downloaded copies were deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** GGUF model shards, MTP/draft files, vision projectors and separate Engram tables in GGUF form. No pickle weights.
- **Optional helper scripts:** `MTP/graft_mtp.py` downloads byte ranges from the same Hugging Face repository using local Hugging Face authentication headers and rewrites MTP data in place after SHA-256 checks. `engram/set_split.py` makes a two-byte local edit to a GGUF split header. Neither is required for a fresh download, and both should be skipped for offline use.
- **Network, telemetry and installs:** The only network destination in the helper scripts is Hugging Face. No telemetry, install hooks, or dependency installation files found.
- **Obfuscation and binaries:** No dynamic execution, encoded executable blobs, or prebuilt executables found.
- **Loading:** Load the GGUF files directly with `llama.cpp`; no `trust_remote_code` is required.
