# tela v0.5.23: static diff audit 2026-12-17

- Release: https://github.com/sfumato-ai/tela/releases/tag/v0.5.23 (BSL-1.1 = Business Source License 1.1, unchanged)
- Released 2026-12-16 10:08 AM ET. Tag commit b834b2b. Diff audited: v0.5.22..v0.5.23 (76 files, about 3,570 lines added).
- Release binaries: built by the GitHub Actions "Release (Linux + Windows)" workflow on the tag push (run succeeded in 37 min). SHA256SUMS.txt published. Linux cu128 and cu134 archives plus w4a4 kernel libraries.
- What is new: --spectral (Spectral Tracing, coarse-to-fine 2D DCT (discrete cosine transform) latent diffusion: early steps run at 0.65x latent size, then lift to full size; no extra weights). Author numbers on an RTX 4090, INT8 DiT (diffusion transformer), 6-step lcm, Spark attention on, 73 frames: about 1.30x faster DiT time, 1.23x faster total, +8.5 MiB VRAM. Also: BT.709 colour tags in MP4 output, per-request LoRA switches over tela serve HTTP, default preset kept when its checkpoint is named, warn-and-skip for unsupported AdaLN LoRA keys, installer detects newer driver "CUDA UMD Version" text.
- Method: static read of the diff only. Nothing was built or run.

## Findings
- No new network code in the engine. New URLs are README/docs links (arXiv papers).
- install.sh / install.ps1: one-line regex change for driver CUDA detection; download targets unchanged (github.com release assets).
- CI only: the release workflow now downloads ccache 4.10.2 from github.com/ccache (no checksum) and uses ccache/actions cache. This touches the build machine, not users; it slightly widens the build supply chain.
- .bin hits are HTTP fuzz test corpus files, not model weights.
- Unchanged from v0.5.22: TAEH3 preview decoder auto-download from huggingface.co when missing; model flags given an https URL download from huggingface.co or civitai.com only; TELA_OFFLINE=1 / --offline blocks both.
- --spectral cannot be combined with --extend, --dub, --latent-upscaler, --facefix, --denoise < 1, windowed runs or guidance stages.

## Verdict: clean but phones home (unchanged: preview decoder and URL model flags reach huggingface.co / civitai.com only). A static audit is not a guarantee.
