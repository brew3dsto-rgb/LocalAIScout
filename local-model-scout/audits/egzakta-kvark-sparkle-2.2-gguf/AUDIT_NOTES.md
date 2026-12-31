# Static Security Audit — Egzakta/Kvark-Sparkle-2.2-35B-A3B-GGUF

- **Repository:** https://huggingface.co/Egzakta/Kvark-Sparkle-2.2-35B-A3B-GGUF
- **Audited revision:** b71d86aaf8b9badd7567fac54094a8f1f851b37c
- **Audit date:** 2026-12-31 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Files:** Seven GGUF files, including the vision projector, drafts and an importance matrix. SHA256SUMS is provided. Only this GGUF repository was audited; sibling format repositories were not.
- **Weights:** No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install scripts or bundled dependency manifests in the repository.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Caveat:** Benchmark and quality claims on the model card are the publisher's own.
- **Offline first run:** Download only the needed files, then launch with local files and HF_HUB_OFFLINE=1.
