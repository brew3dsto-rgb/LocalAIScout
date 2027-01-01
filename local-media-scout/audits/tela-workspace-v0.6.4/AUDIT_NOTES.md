# Static security audit — mangfufu/tela-workspace v0.6.4

- **Audited:** 2027-01-01
- **Source:** https://github.com/mangfufu/tela-workspace (revision 5f9cfc0)
- **Licence:** Apache-2.0; the separate tela engine uses Business Source License 1.1.
- **Repository age and author history:** Repository created 2026-12-16, 28 stars; owner account created 2020-03-11, 22 public repositories.
- **Release binaries / CI:** Linux and Windows archives are attached to the release. There is no CI workflow in this repository; the archives were uploaded by a user account, and CI provenance could not be confirmed. GitHub lists archive digests. The downloaded tela engine itself is the existing CI-built tela release.
- **Install scripts and dependencies:** Launcher installs missing components on first start. Only required dependency is Pillow>=10.0 (not fully pinned); optional flow correction installs NumPy and OpenCV headless wheels. No typosquatting-like packages found.
- **Findings:** At startup, contacts api.github.com to check latest releases of tela-workspace and tela; it does not install updates automatically. On first launch, if tela is missing, it downloads a pinned tela v0.6.3 archive from GitHub (or a user-configured mirror first) and verifies its SHA-256; if Pillow is missing, it installs Pillow from the Python package index. The model catalog links to Hugging Face and hf-mirror.com. The web UI listens only on localhost. No telemetry or bundled model weights found.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. 
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
