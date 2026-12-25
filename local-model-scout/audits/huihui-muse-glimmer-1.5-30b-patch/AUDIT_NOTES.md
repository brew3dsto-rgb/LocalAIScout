# Static Security Audit: huihui-ai/Huihui-Muse-Glimmer-1.5-30B-abliterated-GGUF (`patch-unsloth`)

- **Date:** 2026-12-25 (America/New_York)
- **Target:** [huihui-ai/Huihui-Muse-Glimmer-1.5-30B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Muse-Glimmer-1.5-30B-abliterated-GGUF) (`patch-unsloth/patch-unsloth-Muse-Glimmer-1.5-30B-dec.py`, 9,227 B, 262 lines; `patch-unsloth-all/*.gguf`)
- **Method:** Static inspection of the full Python patcher script, `README-patch-unsloth.md`, and repository file listing via HTTPS raw fetch (no code executed). **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
1. **Dependencies & imports:** Uses only Python standard library (`argparse`, `os`, `re`, `glob`, `pathlib`, `typing`, `shutil`) plus `gguf` and `numpy`. No install hooks (`setup.py`/`pyproject.toml`) and no prebuilt binaries.
2. **Code behavior:** Reads local `.gguf` tensor shards from `--patch-path` and replaces selected `attn_output` and `ffn_down` tensors in a local input `.gguf` across the user-chosen `--start-layer`..`--end-layer` range, writing a new `.gguf` to `--output-path`. Static scan found zero network calls, zero telemetry/analytics, zero `subprocess`/`os.system` calls, zero `eval`/`exec`/base64 obfuscation, and zero pickle (`.pt`/`.pkl`) loading.
3. **Storage note:** `patch-unsloth-all/` holds two `.gguf` patch shards totaling **53.18 GB** (`28.51 GB + 24.68 GB`) to cover all quant types from `UD-IQ2_M` to `BF16`; remove the patch shards after generating the patched GGUF on tight-storage machines.
4. **Licence:** Apache-2.0.

## Recommendation
Safe to run offline in a local Python environment with `gguf` and `numpy` installed.
