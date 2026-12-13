# Audit: ComfyUI-QuantFunc + QuantFunc/Minimax-H3-Quantfunc-4bit (2026-12-13)

Static audit only: code was read on an isolated box, never run.

- Repo: https://github.com/QuantFunc/ComfyUI-QuantFunc (release v0.0.21-engine-0.0.27, 2026-12-12 1:58 PM ET; HEAD b670f8a)
- Weights: https://huggingface.co/QuantFunc/Minimax-H3-Quantfunc-4bit (modified 2026-12-12; INT4 r128 4-step FL2VA / 8-step Ref2VA about 12.4 GB, INT8 ConvRot 4/6-step about 21 GB)
- Licence: dual. Python plugin source is open (terms at quantfunc.com, licence field NOASSERTION); the inference engine (libquantfunc.so, libquantfunc_kernels.so) is proprietary, closed source, under a separate EULA (MYNDEER LLC).
- Repo age / author: created 2026-03-26, 175 stars, mainly one committer.
- Release binaries: the engine is not in the repo. qf_engine.py / update.py download it from modelscope.cn (QuantFunc/Plugin) or GitHub release "engine-artifacts" with SHA checks. No evidence these binaries are CI-built from public source; they cannot be audited.

## Findings
- All inference runs inside the closed engine binary, so the code that matters cannot be statically audited.
- QuantFunc INT4 checkpoints (the only new part for this stack) need a one-time HTTPS "metadata" download on first load, tied to an API key field (qf_ keys, a starter key in config.default.json). That is effectively a licence/activation gate on a hosted service.
- The Python side looks careful (HTTPS only, SSRF guards, no telemetry claimed in docs/NETWORK.md, key never saved in workflows), and INT8/NVFP4 paths are documented as offline. Face-detect model auto-downloads from Hugging Face / insightface GitHub release on demand.

## Verdict: rejected
Unauditable proprietary engine binary plus a key-gated network fetch for the INT4 models. Does not meet the fully local, auditable rule.
