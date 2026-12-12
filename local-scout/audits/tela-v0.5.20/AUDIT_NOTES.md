# tela v0.5.20: static audit 2026-12-12

- Repo: https://github.com/sfumato-ai/tela/releases/tag/v0.5.20 (BSL-1.1 = Business Source License 1.1, same as earlier releases)
- Released 2026-12-12 7:42 AM ET. Tag commit 181e218 (a version bump on top of main). Diffs audited: v0.5.19..0b029ce (previous audit, see tela-main-2026-12-11) and 0b029ce..v0.5.20 (this audit, 30 native and CI files, about 740 lines added).
- Release binaries: built by the GitHub Actions workflow "Release (Linux + Windows)" (run on the tag push, success 2026-12-12 7:05 AM ET). SHA256SUMS.txt is published. Linux builds come in cu128 and cu134 (CUDA 12.8 and 13.4); w4a4 kernel libraries ship alongside.
- What is new since v0.5.19 (release notes): native 3D-convolution latent upscaler with two-stage 2+1 / 3+1 schedules and SelfLift; ControlNet-Union v2 for MiniMax-H3 plus a 16 GB streaming race fix; RelayVSR at x4; --dial steering vectors; --ref <path>:match|:max|:prompt; Turing (sm_75) kernel support; deterministic GroupNorm; FP8 video VAE decoder accumulates in FP32.
- Method: static read of the diff only. Nothing was built or run.

## Findings
- Native engine (native/, tests excluded): no added URLs, HTTP clients, sockets, downloads, telemetry, system()/popen or base64. The only grep hits were a CLI option name ("prompt-refs", marked HttpPolicy::deny, meaning the local server rejects it) and a GPU-to-host copy called download() inside a test.
- CI change: one added self-test step for the style scanner. A CLA (contributor licence agreement) signature record was added to .github/cla-signatures.json.
- install.sh still downloads the release archive from github.com/sfumato-ai/tela only when you run it.
- No binaries are committed to the repo. tela reads safetensors weights.

## Verdict: clean. A static audit is not a guarantee.
