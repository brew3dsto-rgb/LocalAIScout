# Audit: mrsirg97-rgb/NemoChonk-Nano-95B-A7B-Preview-liberated-GGUF

Audited 2026-12-20 on the box (static metadata and file-listing review; no code executed).

- **url**: https://huggingface.co/mrsirg97-rgb/NemoChonk-Nano-95B-A7B-Preview-liberated-GGUF
- **version**: 2026-12-19 (updated 2026-12-20; 2,241 downloads)
- **verdict**: clean
- **licence**: Mistral 5 Ecosystem Open-Weight License (`LICENSE.md`)
- **weights / code**: Pure `.gguf` weight files only (IQ1_M QAT ~31 GB across 2 shards, MXFP4 ~58.5 GB across 4 shards, Pixtral BF16 vision encoder `mmproj` 3.34 GB) plus markdown docs. Zero Python scripts, zero pickle files.
- **caveat**: Requires `libosmos` v0.32.2+ engine fork (`github.com/mrsirg97-rgb/libosmos`), which has not been audited here.
- **tiers**: 5090-3090-96gb, 5090
