# Audit: CodecOPSD

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/Kiteretsu77/CodecOPSD
- **version**: HEAD 8458195 (2026-12-05)
- **verdict**: clean but phones home
- **licence**: CodecOPSD License: research use free incl. companies; commercial use needs separate licence
- **age**: created 2026-11-22, 30 commits, 2 authors (Boyang Wang / Adobe research co-authors)
- **ci**: none; release wheels uploaded manually
- **notes**: Research diffusers pipeline: hf_hub_download/snapshot_download of models and LoRAs (low-rank adaptations) from HF (Hugging Face); inference/extreme/taeh3.py downloads TAEH3 (tiny autoencoder for H3) weights from raw.githubusercontent.com (madebyollin/taehv, pinned commit). Weights HikariDawn/CodecOPSD-H3-Ref2VA (reference-to-video-and-audio) are safetensors (2.6 GB adapter). Not needed standalone: tela already integrates it.

Raw grep output: .scan_raw.txt (from ../scan.sh)
