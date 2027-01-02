# Static security audit — rld-h3-singularity-voice-lora

- **Audited:** 2027-01-02
- **Source:** https://huggingface.co/RLDResearch/rld-h3-singularity-voice-lora (revision 2841533)
- **Licence:** Model card lists the MiniMax-H3 Community License; the repository LICENSE file is MIT. Follow the stricter terms until clarified.
- **Repository age and author history:** Model repository created 2027-01-01 UTC. Publisher Hugging Face account created 2027-01-01, with 3 public models and no followers.
- **Release binaries / CI:** Model repository; no release binaries or continuous integration workflows.
- **Install scripts and dependencies:** No installer or dependency file. One optional script checks workflow connections using only Python's standard library.
- **Findings:** Inspected the safetensors header without loading the weights: 324 tensors, all BF16 or 32-bit floating point. No pickle files, install scripts or network code found; both workflows contain no URLs. The publisher account was created on 2027-01-01, minutes before this model, so there is little history to judge it by. Verify the downloaded file's SHA-256 against the release manifest.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. Model metadata, repository files, workflows and the safetensors header; full weights were not downloaded.
- **Matching tiers:** 5090-3090-96gb, 5090, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
