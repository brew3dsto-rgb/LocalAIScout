# Comfyui-SenseNova-Realita-T8 (T8mars): static audit 2026-12-13

Static audit only: code was read on an isolated box, never run. A static audit is not a guarantee.

- Repo: https://github.com/T8mars/Comfyui-SenseNova-Realita-T8 (created 2026-12-12, one commit 99eea04, 2 stars, v1.0.0). Maintainer is the creator who publishes as T8star (public Bilibili/YouTube channels linked in the README). Brand new, one author: experimental.
- Licence: code Apache-2.0; model files fall under the MiniMax-H3 community licence (Excluded Territories include the United States, European Union, United Kingdom and Republic of Korea; see the SenseNova-Realita notes).
- What it is: native ComfyUI nodes for SenseNova-Realita (Ref2VA, RefA2V, RefA2VA workflows) with GGUF (Q4_0, Q6_K, Q8_0), FP8 and BF16 loading, live motion editing, plus a separate Windows-only "Studio" desktop app. README says Q4_0 with Triton was tested on a 24 GiB RTX 5090 laptop GPU; resident_gib=0 loads block by block when VRAM is tight. Q4_0 needs about 41 GB of disk.
- Release binaries: GitHub Releases hold node and Studio updates only (Python runtime and weights excluded). Publish workflow only. A separate full Windows bundle is distributed through a third-party file host: not audited, not relevant on Linux.

## Findings
- Model download is explicit: install_models.py / realita_native/download.py call hf_hub_download for pinned revisions, then check size and SHA-256 per file. Default source is the upstream repos; the "t8star" mirror (https://huggingface.co/t8star/Comfy-SenseNova-Realita) is gated and needs a Hugging Face login. Nothing downloads when ComfyUI starts or a graph runs.
- install_examples.py / realita_native/examples.py fetch example inputs with urlopen from raw.githubusercontent.com at a pinned commit of the official repo (run by hand).
- desktop/studio_update.py (Windows Studio only, not loaded by ComfyUI) asks the GitHub releases API, downloads an update zip, validates the file list and does compile() as a syntax check only; it does not exec.
- nodes.py registers one local HTTP route (/realita/cues/<session>) on ComfyUI's own server for live motion cues. desktop/start.py binds 127.0.0.1.
- subprocess: nvidia-smi style memory probes (memory.py, app.py) and xdg-open. No eval/exec/base64; no pickle/torch.load; dependencies are lower-bounded ranges (diffusers pinned ==0.40.0).

## Verdict: clean but phones home (only when you run the installer: huggingface.co for weights with pinned revision + SHA-256 check, raw.githubusercontent.com for example inputs; Windows Studio self-updates from github.com). A static audit is not a guarantee.
