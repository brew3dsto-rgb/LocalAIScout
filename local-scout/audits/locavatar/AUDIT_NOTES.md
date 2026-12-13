# LocAvatar (locraftapp/locavatar): static audit 2026-12-13

Static audit only: code was read on an isolated box, never run, not built. A static audit is not a guarantee.

- Repo: https://github.com/locraftapp/locavatar (organisation account; repo created 2026-12-09, last push 2026-12-13; about 176 stars; shallow clone showed commit 8cf5380; 357 tracked files, ~41 MB incl. vendored CUTLASS). Real-time local interactive avatar stack: native C++20/CUDA engines for Vidu S3 (Avatar mini) and SenseNova-Realita (H3), with local ASR (SenseVoice-Small INT8), TTS (MOSS-TTS-Nano ONNX), VAD (Silero) and NanoVSR upscaling, plus a small web UI.
- Licence: "other": Vidu S3 Community Model License plus MiniMax-H3 community licence (THIRD_PARTY_NOTICES.md). Both list the United States, European Union, United Kingdom and Republic of Korea as Excluded Territories unless separately authorised. Vidu also requires the "Vidu S3" label on commercial products.
- Hardware per the README (author numbers, RTX 5090): Vidu S3 CLI 40.66 fps at 768x1280 (peak 18.1 GiB), live web mode peak 30.4 GiB; SenseNova-Realita H3 29.0 fps at 480x640, peak 24.3 GiB (SVDQuant NVFP4); original H3 Pi-H3 2-step 22.2 GiB. Build targets documented: CUDA arch 89 (Ada) and 120 (Blackwell). No Ampere (sm_86) target is documented.
- Weights: https://huggingface.co/locraftapp/vidu-s3-avatar-mini-int4 (10 .safetensors 55 GB, 10 ONNX files; the .data files are ONNX external data) and https://huggingface.co/locraftapp/h3-realtime (10 .safetensors 92 GB incl. NVFP4 ConvRot and SVDQuant NVFP4 H3 DiTs, a 16.5 GB NVFP4 text encoder, VAEs; 4 small demo .mp4). Both repos are 2-4 days old, from the same new organisation, third-party conversions of the official models. No pickle (.pt/.bin/.ckpt) files in either listing.
- Release binaries: none. Everything is built locally with CMake. Vendored third_party/cutlass is NVIDIA's open-source CUTLASS headers.

## Findings
- C++/CUDA engines (engines/nvidia/*): grep for libcurl, sockets, getaddrinfo, system()/popen found nothing outside vendored third_party. I did not read all engine code line by line.
- Python web bridge (apps/web/server): aiohttp server binds 127.0.0.1 by default and checks the browser Origin header. Outbound calls: only an OPTIONAL chat endpoint. .env.example lists an OpenAI-compatible endpoint (the sample value points at a hosted provider, DeepSeek) with an empty API key; with no endpoint the avatar answers from built-in pre-rendered replies. If you fill it in with a cloud provider, your chat text leaves the box; use a local OpenAI-compatible server (llama.cpp etc.) instead. Public endpoints must be HTTPS; private/plain HTTP only when the endpoint is named in the env file.
- subprocess is used to start the local engine processes and ffmpeg/ffprobe/nvidia-smi probes. No eval/exec/base64/pickle.
- Install: docs tell you to pip install torch 2.8.0 from download.pytorch.org (cu128), aiohttp, aiortc, numpy, onnxruntime-gpu<1.27, sentencepiece, PyYAML (version ranges), run npm ci for the web UI (package-lock.json pins registry.npmjs.org packages) and cmake. The model downloads use huggingface-cli by hand.
- A demo launch script has a leftover developer path as the default for the H3 model folder; override it with the H3_MODELS variable.

## Verdict: clean but phones home (only the optional user-configured LLM endpoint at runtime; huggingface.co / pytorch.org / npm registry only when you install by hand). Unverified: engine C++ not fully read; weights not inspected. A static audit is not a guarantee.
