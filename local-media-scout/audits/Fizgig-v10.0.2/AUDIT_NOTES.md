# Static security audit — Fizgig-v10.0.2

- **Audited:** 2027-01-02
- **Source:** https://github.com/shootthesound/Fizgig (revision d10ee01)
- **Licence:** Apache-2.0; base models retain their own licences.
- **Repository age and author history:** Repository created 2026-04-20, 959 stars; owner account (User) created 2022-08-02, 31 public repositories.
- **Release binaries / CI:** Source-only release; no release binaries. GitHub Actions runs checks and has a container build workflow.
- **Install scripts and dependencies:** Manual installer creates a separate environment and downloads pip, uv and dependencies from PyPI and download.pytorch.org. Most dependencies are pinned; some have only ranges. Use a separate environment because it pins its own PyTorch versions.
- **Findings:** At startup, contacts the Git origin (GitHub for a normal clone) to check for newer releases; this can be disabled under Preferences > Network. Downloads models from Hugging Face, optional masks from Google storage, sample clips from Zenodo and datasets from Hugging Face or Google Drive. Optional RunPod integration contacts RunPod only when managing cloud machines. Disables ONNX Runtime and Hugging Face telemetry unless the environment overrides it. Bundled weight file is safetensors; one training path loads a saved optimizer file with unrestricted torch.load, so resume only from trusted training files.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. Large project; scanned the full tracked source and read the installer, update checker, model-download helpers and flagged code.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
