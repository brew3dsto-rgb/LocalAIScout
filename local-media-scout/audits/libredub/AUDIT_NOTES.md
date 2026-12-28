# Static security audit — HectorRguez/libredub

- **Audited:** 2026-12-28
- **Source:** https://github.com/HectorRguez/libredub (revision f354228)
- **Licence:** MIT (code); separate model licences
- **Repository age and author history:** Repository created 2026-12-05, 14 stars; owner account created 2021-10-25, 7 public repositories.
- **Release binaries / CI:** Distributes a prebuilt container image from ghcr.io; build provenance not verified.
- **Install scripts and dependencies:** Standard setuptools build; normal use is a Docker container.
- **Findings:** Automatically downloads missing weights from github.com, raw.githubusercontent.com (unpinned branch) and huggingface.co, and clones an unpinned OpenVoice repository. Several downloaded checkpoints are loaded with torch.load(weights_only=False), including a Resemble Enhance denoiser checkpoint and face and speaker models.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** none

## Verdict: rejected

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
