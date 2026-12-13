# Audit: MiniMax-H3-Tiny

Audited 2026-12-08 on the box (static review only; no code executed).

- **url**: https://github.com/fuyi25/MiniMax-H3-Tiny ; weights https://huggingface.co/H3-Tiny/MiniMax-H3-Tiny-ComfyUI
- **version**: HEAD 408d92a (2026-11-24); 13 commits 2026-11-19..11-24. Surfaced on X 2026-12-08 (@dextune).
- **verdict**: clean
- **licence**: code Apache-2.0; weights under the MiniMax H3 Community License (LICENSE-MiniMax-H3).
- **age/author**: repo created 2026-11-19, 198 stars; author account fuyi25 created 2024-05, 1 public repo (thin history).
- **ci/binaries**: none; pure Python (h3tiny/, scripts/, comfyui/__init__.py). No release binaries.
- **install hooks**: pyproject.toml plain setuptools, no cmdclass/build hooks. Deps: torch>=2.6, torchaudio, diffusers>=0.42, safetensors, transformers (lower-bound pins, well-known names; optional "kernels" for FA3 (FlashAttention-3)).
- **network**: none found (no requests/urllib/httpx/socket/hf_hub_download/URLs in code). Base model is read from a local diffusers folder.
- **eval/exec/obfuscation**: none. subprocess only in tests/smoke_pipeline.py.
- **weights**: ComfyUI files are .safetensors (14B OKD (distilled from the 33B teacher) Ref2VA (reference-to-video-and-audio) INT8 (8-bit integer) 15.13 GB; 17B Ref2VA/FL2VA (first/last-frame-to-video-and-audio)/FewStep INT8 ~18.1 GB; bf16 28–34 GB). torch.load uses weights_only=True (pruning scripts only).
