# SenseNova-Realita (OpenSenseNova/SenseNova-Realita): static audit 2026-12-13

Static audit only: code was read on an isolated box, never run. A static audit is not a guarantee.

- Repo: https://github.com/OpenSenseNova/SenseNova-Realita (org account; created 2026-12-02, last push 2026-12-11, commit a1441c2, about 307 stars). Real-time streaming audio-video generation for interactive digital humans, built on MiniMax-H3.
- Licence: code Apache-2.0. Weights are governed separately by the MiniMax-H3 community licence, which lists the European Union, United Kingdom, Republic of Korea and United States of America as "Excluded Territories" unless the licensor gives separate authorisation. Check this before use.
- Release binaries: none. CI workflow (ci.yml) only.
- Weights (official quantised copies by the LightX2V project): https://huggingface.co/lightx2v/SenseNova-Realita-V1.0-FP8 (3 safetensors files, 63 GB: DiT 34 GB, text encoder 26 GB, VAE 3.2 GB), https://huggingface.co/lightx2v/SenseNova-Realita-V1.0-GGUF (Q4_0 DiT 19.9 GB + text encoder 15.3 GB; Q6_K and Q8_0 also), and the standard 144 GB safetensors checkpoint. No pickle files in any of them.
- Hardware: the repo's own inference config is 4 Hopper GPUs with FlashAttention-3. Since 2026-12-11 the README documents RefA2V and RefA2VA on a single 32 GB RTX 5090 through LightX2V FP8 presets (LightX2V is a separate project and was NOT audited here).

## Findings
- Network: only huggingface_hub downloads and from_pretrained() calls for the official model repos (pipeline.py, models/text_encoder.py, models/vae.py, infer.py). No requests/urllib/httpx/socket use, no telemetry, no hardcoded URLs or IPs besides the Apache licence URL.
- Install hooks: pyproject.toml uses hatchling (no custom build hook). Dependencies are mostly pinned; flash-attn-3 comes from a pinned git commit of the Dao-AILab repository.
- eval/exec/base64/pickle/torch.load: none (only model.eval()).

## Verdict: clean (official repo code). LightX2V runtime and the weights themselves were not inspected. A static audit is not a guarantee.
