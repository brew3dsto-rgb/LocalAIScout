# Static Security Audit — `Xylolabs/NemoChonk-Flash-422B-A24B-Preview-GSQ-RCO-GGUF`

- **Repository:** https://huggingface.co/Xylolabs/NemoChonk-Flash-422B-A24B-Preview-GSQ-RCO-GGUF (revision `4cab7b723f7b9aefb43ebb3316bee396cf350484`)
- **Audited:** 2026-12-29
- **Licence:** Mistral 5 Ecosystem Open-Weight License (modified MIT; separate commercial licence for some uses)
- **Method:** Read-only static inspection of pinned copies of the small documentation, metadata and script files, plus the full file manifest. Large weight files and images were checked by manifest only. No code or install script was executed; downloaded copies were deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** GGUF shards and an imatrix, plus JSON allocation data, benchmarks and a Jinja chat template. No pickle weights.
- **Network, telemetry and installs:** No executable code, install hooks, or dependency declarations in the repository. No telemetry mechanism found.
- **Obfuscation and binaries:** No eval/exec code, encoded executable blobs, pickle files, or prebuilt executables found in the inspected files or file manifest.
- **Loading:** Load the GGUF files directly with `llama.cpp`; no `trust_remote_code` is required.
