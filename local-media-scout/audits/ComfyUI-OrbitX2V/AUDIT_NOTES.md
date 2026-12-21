# Audit: OrientLuna/ComfyUI-OrbitX2V v0.9.0 + OrbitX2V engine 0.9.0 (2026-12-21)

Static audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Node repo:** https://github.com/OrientLuna/ComfyUI-OrbitX2V (HEAD `7b5a3f9`, release v0.9.0 published 2026-12-20 2:52 AM ET)
- **Engine repo:** https://github.com/OrientLuna/OrbitX2V (HEAD `b9b9f79`, v0.9.0); PyPI package `orbit-x2v` 0.9.0 is a pure-Python wheel (`py3-none-any`)
- **Licence:** Apache-2.0 (both repos and the PyPI package)
- **Repo age / author:** node repo created 2026-12-01 (27 stars); engine repo created 2025-11-29 (2 stars). Small, young author account with daily releases since mid-December.
- **Release binaries:** no release assets on GitHub; the engine is distributed as a pure-Python PyPI wheel built by `publish-pypi.yml` CI. No compiled blobs in the source trees.
- **History:** listed as "pending (runtime not audited)" on 2026-12-05; audited now after the v0.9.0 release.

## Findings
- **What it does:** ComfyUI nodes for the OrbitX2V runtime: MiniMini-H3 (including NVFP4, SVDQuant W4A8 and pi-H3 variants), FastH3-Omni, Wan 2.2, LTX-2.5 and HunyuanVideo 1.5, with block streaming for 10-16 GB cards, fast VAE decode, StepCache, and (v0.7-v0.9) `sage_fp8_attention` for `sm_120` and `sparse_attention` choices (Sol-Attn / SLA / VSA2).
- **Network:** the node loader uses `huggingface_hub.snapshot_download` when `model_root` is a Hugging Face repo ID rather than a local folder; the mirror dropdown can point it at `hf-mirror.com`. A local path bypasses the network. The engine CLI does the same. The engine's `parallel/disaggregated_rpc.py` is an HTTP client/server for multi-machine stage splitting (targets are user-configured; loopback URLs in source). `urllib` in `ci/resolve_comfyui.py` is CI-only. "Telemetry" strings refer to local `[orbit:perf]` log lines, not uploads.
- **Remote code guard:** `_assert_trusted_model_root` blocks untrusted LingBot model folders that would execute model Python code.
- **Other checks:** no `eval`/`exec`, base64 or obfuscation in runtime code (`subprocess` only in tests); no pickle weights or binaries in either repo. Dependencies are common packages (`orbit-x2v`, `comfy-kitchen`, `huggingface-hub`, `diffusers`, `accelerate`, `safetensors`, `psutil`, `numpy`, `pillow`); standard setuptools build backend, no custom build hooks.
- **Caveat:** the sparse-attention backends can change composition and motion, per the README.

## Verdict: clean but phones home
Contacts `huggingface.co` (or `hf-mirror.com` if selected) only when a loader's `model_root` is a repo ID. Fill in local folder paths for every model, install `orbit-x2v` from a pre-downloaded wheel, and start ComfyUI offline with `unshare -rn` or `firejail --net=none`.
