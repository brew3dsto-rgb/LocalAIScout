# LoyalAI/Loyal-Puli-30B (2026-12-22) static security audit

Static audit only: files were read via HTTPS on the box, never executed. A static audit is not a guarantee.

**Verdict: clean** (CUDA path makes zero network calls; optional macOS MLX `--draft` flag downloads a draft model from Hugging Face)

## Scope read
- Weight files: `embedding.st`, `head.st`, `layer-00.st`..`layer-51.st`, `scales.st` (safetensors format, 6.9 GB total) plus `SHA256SUMS`.
- All Python files in the repository: `chat.py` (75 lines), `codec.py` (52 lines), `fa.py` (32 lines), `packed_ops.py` (51 lines), `streaming.py` (276 lines), `unpack.py` (70 lines), `puli_mlx.py` (252 lines), and `dflash_mlx.py` (500 lines).
- License: `LICENSE-NAL.txt` (No Anthropic License v1.0).

## Checks
- **Network calls / telemetry:** Zero network calls, telemetry, or analytics in `chat.py`, `codec.py`, `fa.py`, `packed_ops.py`, `streaming.py`, `unpack.py`, and `puli_mlx.py`. `chat.py` loads the tokenizer with `local_files_only=True`. Only `dflash_mlx.py` (Apple Silicon MLX draft runner) imports `huggingface_hub.snapshot_download` to fetch `z-lab/Muse-Glimmer-30B-DFlash2` when `--draft` is explicitly passed.
- **Install hooks / dependencies:** No `setup.py`, `pyproject.toml`, `install.py`, or shell scripts. Requires standard PyTorch, `safetensors`, Triton, and `transformers` (with Muse Glimmer 1.5 support) on CUDA.
- **Obfuscation / dynamic execution:** None. Pattern matches for `eval(` are solely PyTorch `m.eval()` / `model.eval()` and MLX `mx.eval(...)` / `mx.async_eval(...)` calls. No `exec`, `base64`, `subprocess`, `os.system`, or `ctypes`.
- **Weights / deserialization:** No `.pt`, `.pkl`, or `torch.load` calls; all weights are `.st` safetensors loaded via `safetensors.torch.load_file`, with `SHA256SUMS` provided.
- **Prebuilt binaries:** None.
- **Licence note:** `LICENSE-NAL.txt` (No Anthropic License v1.0) is an Apache-2.0 derivative that restricts use by Anthropic / integration with Anthropic products (Section 11) and requires model attribution (Section 10).
