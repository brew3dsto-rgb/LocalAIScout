# Audit: MATLOWAI/minimax-h3-e8-e2m1-hsvd-ldlq-alpha (2026-12-21)

Static audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Source:** https://huggingface.co/MATLOWAI/minimax-h3-e8-e2m1-hsvd-ldlq-alpha (created 2026-12-19; 51 downloads)
- **Licence:** MiniMax H3 Community License Agreement (weights); Apache-2.0 (Triton modules)
- **Files:** 7.65 GB checkpoint in a custom `mainodes_e8_e2m1_18b_v1` format, plus seven Python files (ops, quantizer, SM120 Triton kernels, verifier), previews.
- **Code scan:** imports only `torch`, `numpy`, `safetensors`; loads via `safetensors` only; no network calls, `subprocess`, `eval`/`exec` or pickle.
- **Fit:** standalone PyTorch only (no ComfyUI loader), Blackwell `sm_120` Triton kernels, alpha quality.

## Verdict: skipped (alpha, no ComfyUI path)
Code looks clean, but there is no ComfyUI node or CLI integration. Not reported.
