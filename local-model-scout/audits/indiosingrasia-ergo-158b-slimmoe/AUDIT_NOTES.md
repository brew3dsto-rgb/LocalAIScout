# Static Security Audit — indiosingrasia/Ergo-158B-A27.5B-SlimMoE-v4.1

- **Repository:** https://huggingface.co/indiosingrasia/Ergo-158B-A27.5B-SlimMoE-v4.1
- **Audited revision:** 75b3be638b10856d962a3047d2694814716deb23
- **Audit date:** 2026-12-31 (America/New_York)
- **Licence:** Amazon Ergo Open Weight License
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Files:** Three GGUF files and a README. The separately hosted conversion repository, patches and external draft model were not audited.
- **Weights:** No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, pyproject.toml, install scripts or bundled dependency manifests in the repository.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Caveat:** Benchmark and quality claims on the model card are the publisher's own.
- **Offline first run:** Download only the needed files, then launch with local files and HF_HUB_OFFLINE=1.
