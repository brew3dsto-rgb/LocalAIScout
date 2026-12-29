# Static Security Audit — `JackAgentLead/NemoChonk-Diet-95B-A7B-K384-GGUF`

- **Repository:** https://huggingface.co/JackAgentLead/NemoChonk-Diet-95B-A7B-K384-GGUF (revision `bf7de48fd81b675c9a27ad6face767cd93fc871f`)
- **Audited:** 2026-12-29
- **Licence:** Mistral 5 Ecosystem Open-Weight License (modified MIT; separate commercial licence for some uses)
- **Method:** Read-only static inspection of pinned copies of the small documentation, metadata and script files, plus the full file manifest. Large weight files and images were checked by manifest only. No code or install script was executed; downloaded copies were deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** One GGUF model and one GGUF vision projector, plus documentation and an image. No checksum file is published.
- **Network, telemetry and installs:** No executable code, install hooks, or dependency declarations in the repository. No telemetry mechanism found.
- **Obfuscation and binaries:** No eval/exec code, encoded executable blobs, pickle files, or prebuilt executables found in the inspected files or file manifest.
- **External link:** The card links to a separate GitHub project, which was not audited and is not required to load the GGUF.
- **Loading:** Load the GGUF files directly with `llama.cpp`; no `trust_remote_code` is required.
