# Static Security Audit — `Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-V2-GGUF` & `Kujirachan/Muse-Glimmer-1.5-30B-GSQ-RCO-CHiPS-Abliterated-V2-GGUF`

- **Repository:** https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-V2-GGUF (revision `0532e26fb0501158e169d49399fcfebd42934c3b`)
- **Repository:** https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-GSQ-RCO-CHiPS-Abliterated-V2-GGUF (revision `f18d1e465023eedc5261867bdf597993fbcd2c2e`)
- **Audited:** 2026-12-29
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of pinned copies of the small documentation, metadata and script files, plus the full file manifest. Large weight files and images were checked by manifest only. No code or install script was executed; downloaded copies were deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Re-audit:** Both repositories replaced their weights with the V3 update while retaining V2 filenames. Published SHA-256 checksum files were updated.
- **Weights:** Both repositories contain GGUF weights and documentation only.
- **Network, telemetry and installs:** No executable code, install hooks, or dependency declarations in the repository. No telemetry mechanism found.
- **Obfuscation and binaries:** No eval/exec code, encoded executable blobs, pickle files, or prebuilt executables found in the inspected files or file manifest.
- **Loading:** Load the GGUF files directly with `llama.cpp`; no `trust_remote_code` is required.
