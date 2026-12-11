# tela main after v0.5.19 (unreleased): diff audit 2026-12-11

- Repo: https://github.com/sfumato-ai/tela (BSL-1.1)
- Checked: v0.5.19..origin/main at 0b029ce (2026-12-11 7:13 AM ET). 529 files, about 14k lines added. No new tag yet.
- What's new:
  - native 3D-Conv latent upscaler (2+1 / 3+1 two-stage) and SelfLift, option latent-upscaler=<name|path>[:<S1>+<S2>][:split=<sigma>][:size=WxH|x<scale>][:denoise=<d>], weights looked up in latent_upscale_models (#259, merged 2026-12-10 6:48 PM ET)
  - ControlNet CLI + MiniMax-H3 Fun ControlNet-Union v2, plus a 16 GB streaming race fix (#277)
  - --ref <path>[:match|:max] for ComfyUI ref_image_size parity (#273)
  - model-agnostic --dial steering vectors (#287)
  - RelayVSR x4 as well as x2 (#291)
  - Spark tweaks (#257, #286), FP8 VAE decoder attention accumulated in FP32 (#270), Turing sm_75 backend (#235)
  - namespace rename h3 -> tela (#279)
- Method: static read of the diff only. Nothing was built or run.

## Findings
- Native engine (tests and third_party excluded): no added URLs, HTTP clients, sockets, downloads or telemetry. Subprocess use is the existing local nvidia-smi / ffmpeg probing.
- No new committed binaries or weight files.
- The latent upscaler loads a user-supplied checkpoint from the local latent_upscale_models folder; no auto-download was found.
- serve/: the only change is in auth.h (local API-key auth), with no new outbound calls.

## Verdict: clean (diff vs the clean v0.5.19). Unreleased, so re-audit the tag when it is cut. A static audit is not a guarantee.
