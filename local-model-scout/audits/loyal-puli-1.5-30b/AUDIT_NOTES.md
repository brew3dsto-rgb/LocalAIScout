# Static Security Audit: LoyalAI/Loyal-Puli-1.5-30B

- **Date:** 2026-12-24 (America/New_York)
- **Target:** [LoyalAI/Loyal-Puli-1.5-30B](https://huggingface.co/LoyalAI/Loyal-Puli-1.5-30B) (`chat.py`, `codec.py`, `fa.py`, `SHA256SUMS`, `.st` safetensors weights)
- **Method:** Static inspection of all Python runner files and repository file listing via HTTPS raw fetch (no code executed). **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
1. **Weights format:** Packed ternary (`-1/0/+1`) layer weights stored as `.st` safetensors files (`embedding.st`, `head.st`, per-layer `.st`) with a `SHA256SUMS` manifest — no pickle (`.pt`/`.pkl`/`.bin`) weights.
2. **Runner scripts (`chat.py` 3,565 B, `codec.py` 2,083 B, `fa.py` 1,392 B):** Pure PyTorch / Triton / `safetensors` / `transformers` inference wrapper. Static scan found zero network calls, zero telemetry/analytics, zero `subprocess`/`os.system` calls, zero `eval`/`exec`/base64 obfuscation (the single `eval(` substring match is PyTorch's `m.eval()`), and no install hooks or prebuilt binaries.
3. **Licence:** `No Anthropic License v1.0` (`LICENSE-NAL.txt`, Apache-2.0 derivative restricting Anthropic usage/integration and requiring attribution).

## Recommendation
Safe to test locally in a standard Python virtual environment with `HF_HUB_OFFLINE=1` after downloading and verifying `SHA256SUMS`.
