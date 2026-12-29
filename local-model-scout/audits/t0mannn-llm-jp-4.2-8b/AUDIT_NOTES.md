# Static Security Audit — `T0MANnn/llm-jp-4.2-8b-thinking-imatrix-GGUF`

- **Repository:** https://huggingface.co/T0MANnn/llm-jp-4.2-8b-thinking-imatrix-GGUF (revision `030ddf0ae564dd96bec6e3805e0bee09c3ce88c5`)
- **Audited:** 2026-12-29
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of pinned copies of the small documentation, metadata and script files, plus the full file manifest. Large weight files and images were checked by manifest only. No code or install script was executed; downloaded copies were deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** Nine GGUF quantizations with a published SHA-256 checksum file. Custom tokenizer code exists in the separate base-model repository and is not needed to load these GGUFs.
- **Network, telemetry and installs:** No executable code, install hooks, or dependency declarations in the repository. No telemetry mechanism found.
- **Obfuscation and binaries:** No eval/exec code, encoded executable blobs, pickle files, or prebuilt executables found in the inspected files or file manifest.
- **Loading:** Load the GGUF files directly with `llama.cpp`; no `trust_remote_code` is required.
