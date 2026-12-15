# tela v0.5.21: static diff audit 2026-12-15

- Repo: https://github.com/sfumato-ai/tela/releases/tag/v0.5.21 (BSL-1.1 = Business Source License 1.1, unchanged)
- Released 2026-12-14 11:36 AM ET. Tag commit fae3a5f. Earlier audit of unreleased main up to f399522 (2026-12-14) is in tela/AUDIT_NOTES.md and seen.json; this audit covers f399522..v0.5.21 (3 commits, 60 files, about 1,250 lines added).
- Release binaries: built by the GitHub Actions "Release" workflow on the tag push (first run failed, re-run succeeded 2026-12-14 9:45 AM ET). SHA256SUMS.txt published. Linux cu128 and cu134 (CUDA 12.8 / 13.4) archives plus w4a4 kernel libraries.
- What is in v0.5.21 (release notes): everything audited on main 2026-12-14 (--extend video continuation, --dub, --guidance/--slg, ComfyUI pack for tela serve, URL model download), plus --metadata embed|sidecar|none and --from replay of a saved render spec, PvFp8 2-CTA attention, NVFP4 GEMM and sm_120a FP4 kernel speedups, fused audio VAE, FP8 path gated to sm_89 and newer.
- Method: static read of the diff only. Nothing was built or run.

## Findings
- No new URLs, HTTP clients, sockets, downloads, system()/popen or base64 in the diff.
- New code dlopens the local NVIDIA management library (libnvidia-ml) to read how much VRAM the tela process itself uses. Local only.
- The word "telemetry" in the diff refers to local performance counters printed in logs; nothing is sent anywhere.
- CI: one added lint self-test step.
- Network behaviour is unchanged from the 2026-12-14 main audit: model flags given an https URL download from huggingface.co or civitai.com (host allow-list, curl), sending HF_TOKEN / CIVITAI_TOKEN to that host only if set. Local paths never touch the network. install.sh downloads the release archive from github.com only when run.
- Unreleased main after the tag (not part of this verdict): native FP16 video VAE decoder (--quant vae-video-dec=fp16), v2 quantizer with SmoothQuant and per-block mixed INT8/INT4/NVFP4, bug-fix batches. A quick grep of that diff found no new network code outside CI and tests.

## Verdict: clean but phones home (only when a model flag is given a URL; contacts huggingface.co / civitai.com). A static audit is not a guarantee.
