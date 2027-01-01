# Static security audit — NikoDemon80/ComfyUI-H3-Motion-Context v1.4.0

- **Audited:** 2027-01-01
- **Source:** https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context (revision a985759)
- **Licence:** GPL-3.0; model licences are separate.
- **Repository age and author history:** Repository created 2026-08-07, 1658 stars; owner account created 2026-02-19, 7 public repositories.
- **Release binaries / CI:** Source only; no compiled release binaries.
- **Install scripts and dependencies:** No install hooks; pyproject contains metadata only and declares no extra Python dependencies.
- **Findings:** The browser contacts civitai.com only when the user clicks the LoRA hash lookup. Hugging Face is contacted only when the user downloads the optional HeartTranscriptor lyric model; that download is limited to safetensors, JSON and text. Local LLM planning is supported. If the user explicitly selects an online provider (OpenRouter, OpenAI, Gemini, Anthropic or another configured server), prompts and pictures are sent there. No telemetry or install hooks found; the embedded base64 data in the badge script is an image.
- **Scope of scan:** Network clients and hard-coded URLs or addresses, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats. 
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean but phones home

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
