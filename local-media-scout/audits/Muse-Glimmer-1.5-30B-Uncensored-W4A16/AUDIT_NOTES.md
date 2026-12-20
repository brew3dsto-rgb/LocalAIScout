# Audit: felledsequoia/Muse-Glimmer-1.5-30B-Uncensored-W4A16

Audited 2026-12-20 on the box (static metadata and config review; no code executed).

- **url**: https://huggingface.co/felledsequoia/Muse-Glimmer-1.5-30B-Uncensored-W4A16
- **version**: 2026-12-19 (updated 2026-12-20; 21 GB across 11 safetensors shards)
- **verdict**: clean
- **licence**: Muse Glimmer License (`LICENSE` in repo; derived from Apache-2.0 base weights)
- **weights / code**: Pure `.safetensors` (GPTQ INT4 W4A16 `compressed-tensors` for stock vLLM Marlin kernels, BF16 vision tower/embeddings/lm_head) plus JSON and Jinja config files. `config.json` verified `auto_map: false` (no `trust_remote_code` Python execution). Zero pickle files.
- **tiers**: 5090-3090-96gb, 5090, 3090
