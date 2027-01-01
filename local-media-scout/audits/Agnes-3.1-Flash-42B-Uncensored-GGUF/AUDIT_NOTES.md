# Static security audit — smoothovalrock/Agnes-3.1-Flash-42B-A4B-Plato-v1-Heretic-Uncensored-GGUF

- **Audited:** 2027-01-01
- **Source:** https://huggingface.co/smoothovalrock/Agnes-3.1-Flash-42B-A4B-Plato-v1-Heretic-Uncensored-GGUF (revision 728fc9b)
- **Licence:** Custom mitnc-1.0 licence; see its restrictions, including a prohibition on use for Anthropic Claude models. Upstream base model is Apache-2.0.
- **Repository age and author history:** Model repository created 2027-01-01, 1 likes; the author account has 25 public models. Account creation date was not available.
- **Release binaries / CI:** Model repository; no release binaries or CI in the repository.
- **Install scripts and dependencies:** No dependencies declared. Requires a llama.cpp build that supports the qwen4exp architecture and the model card's loading options.
- **Findings:** Weights, adapters and vision projector are all GGUF; no pickle files. The repository contains only models, documentation and a JSON report, with no executable scripts, install hooks or automatic downloads. Hugging Face's pickle and chat-template checks reported safe; other scans were queued.
- **Scope of scan:** The model card and any included scripts were checked for network calls, telemetry, install hooks, obfuscation, dynamic execution, dependencies, automatic downloads and weight formats. Large weight files were checked through repository metadata, not downloaded. 
- **Matching tiers:** 5090-3090-96gb, 5090, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
