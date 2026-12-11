# tela v0.5.19: static audit 2026-12-11

- Repo: https://github.com/sfumato-ai/tela/releases/tag/v0.5.19 (BSL-1.1, same as v0.5.18)
- Released 2026-12-10 9:25 AM ET. Tag commit 50037fd. Diff audited: v0.5.18..v0.5.19 (308 files, about 44k lines added).
- Same code that was diff-audited on 2026-12-10 as "main at d329cc3": d329cc3 is an ancestor of v0.5.19, and the gap is 6 files / 25 lines (release bump and a test include fix).
- Release binaries: built by the GitHub Actions release workflow (run on tag push v0.5.19, success 2026-12-10 8:58 AM ET). SHA256SUMS.txt is published. Linux builds: cu128 and cu134.
- What's new: native RelayVSR + SeedVR2 upscalers behind --upscaler / -i; res_2s sampler; inline --audio partial dialogue lock; optional --api-key on serve /v1; --swiglu-quant opt-out; Wan 2.2 VAE and W4A8/W8A8 kernels; disk cache for H3 prompt encodings; LoRA redesign; byte-based host RAM planner.
- Method: static read of the diff only. Nothing was built or run.

## Findings
- Native engine (native/, tests and third_party excluded): no added URLs, HTTP clients, sockets, downloads or telemetry. The only added URL-like strings are Windows manifest schema URIs. "download" hits are GPU-to-host memory copies. base64 is a local helper for data: URIs.
- install.sh downloads the release archive from github.com/sfumato-ai/tela with curl or wget. That only happens when you run the installer.
- No binaries are committed to the repo. No pickle weights are involved; tela reads safetensors.
- Dev-only scripts noted on 2026-12-10 (docs/HOUSE/gh_poll.py, scripts/profile_mem.py) are still not part of the binary.

## Verdict: clean. A static audit is not a guarantee.
