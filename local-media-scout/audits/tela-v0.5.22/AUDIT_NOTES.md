# tela v0.5.22: static diff audit 2026-12-16

- Release: https://github.com/sfumato-ai/tela/releases/tag/v0.5.22 (BSL-1.1 = Business Source License 1.1, unchanged)
- Released 2026-12-15 7:01 PM ET. Tag commit dd43faf. Diff audited: v0.5.21..v0.5.22 (207 files, about 14,400 lines added, much of it tests and CI gates).
- Release binaries: built by the GitHub Actions Release workflow on the tag push (first run failed, re-run at 6:24 PM ET succeeded). SHA256SUMS.txt published. Linux cu128 and cu134 archives plus w4a4 kernel libraries.
- What is new: native FP16 video VAE (video autoencoder) decoder (--quant vae-video-dec=fp16), native live preview through a 9.9 MB approximate decoder (TAEH3), v2 quantizer (SmoothQuant, NVFP4 Schur-Replay, per-block mixed precision), text=int4 routed to a prebuilt W4A8 checkpoint, a fix for audio/noise state across the SelfLift upscale split, and 12 CUDA race/out-of-bounds fixes.
- Method: static read of the diff only. Nothing was built or run.

## Findings
- New network target: when the preview decoder is requested and taeh3_decoder_int8.safetensors is not found locally, tela downloads it (9.9 MB) from huggingface.co/sfumato-ai/TAEH3 through the existing curl downloader with its host allow-list. Blocked by --offline / TELA_OFFLINE=1; avoid it by placing the file in $TELA_MODELS/vae_approx/ or using --preview linear or off.
- Other new socket code is in tests (local server fuzzing) and tela serve's existing local HTTP server. base64 hits are image encoding for the local API. CI downloads the CUDA keyring from developer.download.nvidia.com (build machine only).
- install.sh unchanged. Model flags given an https URL still download from huggingface.co or civitai.com only (unchanged).
- Unreleased main after the tag (not part of this verdict): --spectral coarse-to-fine sampling, BT.709 MP4 colour tags, per-request LoRA switches over HTTP.

## Verdict: clean but phones home (preview decoder auto-download and URL model flags; huggingface.co / civitai.com only). A static audit is not a guarantee.
