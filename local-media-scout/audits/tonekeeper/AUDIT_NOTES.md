# Static security audit — maya8014/tonekeeper v0.3.0

- **Audited:** 2026-12-28
- **Source:** https://github.com/maya8014/tonekeeper (revision 69d337d)
- **Licence:** GPL-3.0
- **Repository age and author history:** Repository created 2026-11-26, 1 stars; owner account created 2011-12-24, 8 public repositories.
- **Release binaries / CI:** Source only; no compiled release binaries.
- **Install scripts and dependencies:** No install-time scripts; backend/requirements.txt uses well-known packages with lower bounds only.
- **Findings:** Automatically downloads Seed-VC, speaker, vocoder and speech-recognition models from huggingface.co on first use. Several are legacy pickle-format files (.pth, .pt, .bin); some loads fall back to unrestricted torch.load. Installation instructions specify CUDA 12.4, with no documented CUDA 12.8+ or Blackwell support.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** none

## Verdict: rejected

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
