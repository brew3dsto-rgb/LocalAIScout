# Static Security Audit — `TOWIN-AI/Mistral-5-NemoChonk-Nano-95B-A7B-Preview-Uncensored-heretic-NVFP4`

- **Repository:** https://huggingface.co/TOWIN-AI/Mistral-5-NemoChonk-Nano-95B-A7B-Preview-Uncensored-heretic-NVFP4
- **Audited:** 2026-12-28 (read-only static inspection of file manifest and all scripts under `sm120/`; no code executed). **A static audit is not a guarantee.**
- **Licence:** Apache 2.0

## Verdict: `clean`

## Findings
- **Weights:** 4 `.safetensors` shards (66.25 GB total). Zero pickle files or prebuilt binaries.
- **Scripts (`sm120/`):**
  - `build_image.sh` clones `https://github.com/mistral/Mistral5-NemoChonk-Preview` and runs `docker build` locally with `Dockerfile`, `patch-flashinfer.py`, and `nemochonk-sm12x.diff`.
  - `serve.sh` launches the local Docker container bound to `127.0.0.1`.
  - `convert_nvfp4.py`, `nvfp4_routed_experts.py`, and `patch-flashinfer.py` are plain local PyTorch/vLLM/safetensors utilities with no outbound network calls, obfuscation, or telemetry.
