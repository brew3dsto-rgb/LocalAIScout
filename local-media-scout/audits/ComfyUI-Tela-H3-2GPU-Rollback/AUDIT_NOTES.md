# Static security audit — KKLT26/ComfyUI-Tela-H3-2GPU-Rollback v0.5.2

- **Audited:** 2026-12-28
- **Source:** https://github.com/KKLT26/ComfyUI-Tela-H3-2GPU-Rollback (revision 616675b)
- **Licence:** MIT (bridge); Business Source License 1.1 (tela patch).
- **Repository age and author history:** Repository created 2026-12-19, 3 stars; owner account created 2026-10-15, 1 public repositories.
- **Release binaries / CI:** Linux and Windows release binaries are built by GitHub Actions (successful run for v0.5.2) and ship with SHA256SUMS.
- **Install scripts and dependencies:** No install-time scripts. Bridge dependencies: safetensors and av, with lower bounds only.
- **Findings:** Bridge communicates with a local tela server over loopback; no telemetry found. Optional Kaggle benchmark scripts download models from huggingface.co. The bridge reads its own local tail-cache .pt files with unrestricted torch.load; do not import cache files from others. Young author account with one public repository.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5090-3090-96gb

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
