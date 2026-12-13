# Audit: voicebox

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/jamiepine/voicebox
- **version**: HEAD 593f3b4 (2026-12-06)
- **verdict**: clean but phones home
- **licence**: MIT
- **age**: created 2026-01-25, 1122 commits, 126 authors
- **ci**: GitHub releases (Tauri desktop)
- **notes**: Phones home: Tauri auto-updater checks https://github.com/jamiepine/voicebox/releases/latest/download/latest.json (tauri.conf.json); TTS (text-to-speech) model weights downloaded from Hugging Face on first use. No analytics SDK (software development kit) found. backend requires torch>=2.10 (cu128+ wheels -> Blackwell OK). Docker compose available. VRAM not stated.

Raw grep output: .scan_raw.txt (from ../scan.sh)
