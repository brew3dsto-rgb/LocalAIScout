# tela main after v0.5.18 (unreleased): diff audit 2026-12-10

- Repo: https://github.com/sfumato-ai/tela (BSL-1.1, same as the audited v0.5.18)
- Checked: v0.5.18..origin/main at d329cc3 (2026-12-10 07:08 AM ET). 306 files, about 44k lines added. No new release tag yet; the newest release is still v0.5.18. Release binaries were CI-built in earlier audits; nothing to check here until a tag exists.
- What's new: native RelayVSR (2D/3D) and SeedVR2 (3B INT8, 7B INT8/BF16) upscalers behind one --upscaler / -i flag (#238); res_2s (RES4LYF) 2-stage sampler (#232); inline --audio partial dialogue lock (#233); optional --api-key auth on the serve /v1 routes (#231); --swiglu-quant opt-out (#225); Wan 2.2 VAE and W4A8/W8A8 kernels (#197); a byte-based host RAM residency planner (#252).
- Method: static read of the diff only, nothing built or run.

## Findings
- Native engine (native/, tests excluded): no new URLs, HTTP clients, sockets, downloads or Hugging Face calls were added. The only URLs are Windows manifest schema strings. The base64 code is a local helper for data: URIs passed to the server. The eval( matches are test helpers and a Philox RNG function.
- The server change only adds optional API-key authentication. "/health telemetry" in #252 is a local health endpoint that reports memory residency, not outbound telemetry.
- Dev-only scripts, not part of the binary:
  - docs/HOUSE/gh_poll.py runs the gh CLI against GitHub for the maintainers' PR workflow.
  - scripts/profile_mem.py (memory profiler) tries systemd-run --user and, only for --ram-cap, passwordless "sudo -n systemd-run". It does nothing without passwordless sudo. Don't run maintainer scripts.
- Weights: the upscalers load user-supplied checkpoints; no auto-download was found.

## Verdict: clean (diff vs the clean v0.5.18). Re-audit the actual release tag when one is cut. A static audit is not a guarantee.
