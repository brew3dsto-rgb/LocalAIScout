# Audit: tela

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/sfumato-ai/tela
- **version**: v0.4.30 tag (latest GitHub release v0.4.29, 2026-12-06 12:40 UTC)
- **verdict**: clean
- **licence**: Sfumato Source-Available Community License 1.0 (free for individuals/non-commercial and entities under USD 1M revenue AND funding; unchanged since v0.4.11)
- **age**: repo first commit 2026-11-29, 155 commits, 7 authors (main: Francesco Saverio Zuppichini)
- **ci**: yes: release.yml on GitHub Actions builds Linux/Windows binaries with CUDA 12.8 (archs 86;89;120) and publishes SHA256SUMS.txt via github-actions[bot]
- **notes**: Diff v0.4.11..HEAD: 300 files, +14.7k/-10.4k. Network: serve binds 127.0.0.1 by default (native/apps/h3/serve.h); new comfyui/tela_nodes.py talks only to tela serve at http://127.0.0.1:8080 (DEFAULT_SERVER_URL; note port 8080 default). scripts/build_codec_gazer.sh downloads ffmpeg-5.1 from ffmpeg.org with SHA-256 pin at BUILD time only (used by CI), configured with --disable-network. No HF auto-download found in native code; model resolution is local only (~/.tela/models, read-only fallback to $COMFYUI_MODELS; set COMFYUI_MODELS=off to disable). capture/*.py dev tools call local ComfyUI 127.0.0.1:8188 and nvidia-smi (dev only). New features: --canvas/--mask/--denoise partial re-denoise and --facefix (v0.4.30 #76), RefMod pre-encoded refs, --shots storyboard, CodecOPSD --ref-tokens codec (v0.4.12), --ref-cache dna (v0.4.9), NVFP4 attn/GEMM kernels, seam-free INT8 VAE decode default (#64), OpenAI-style /v1 HTTP API.

Raw grep output: .scan_raw.txt (from ../scan.sh)
