# Audit: minimax-h3-blackwell

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/HectorRguez/minimax-h3-blackwell
- **version**: 70cc53c (2026-12-06)
- **verdict**: rejected
- **licence**: MIT wrapper + tela licence
- **age**: created 2026-12-05, 0 stars
- **ci**: docker.yml
- **notes**: One-day-old Docker/Python wrapper around tela; adds HF (Hugging Face) auto-download to /tmp and httpx client to local tela serve. No gain over running tela directly.

Raw grep output: .scan_raw.txt (from ../scan.sh)
