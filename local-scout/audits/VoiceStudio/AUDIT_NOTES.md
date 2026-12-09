# Audit: VoiceStudio

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/debpalash/VoiceStudio
- **version**: HEAD (2026-12-06)
- **verdict**: clean but phones home
- **licence**: AGPL-3.0
- **age**: created 2026-04-09, ~124k stars, ~13.9k forks
- **ci**: desktop releases
- **notes**: Shallow clone, telemetry-focused scan only. Opt-in analytics (analytics_enabled default False) to https://app.supermetry.com via backend/core/analytics.py; opt-in uninstall ping in scripts/uninstall.sh; model downloads from HF (Hugging Face; hf-mirror.com option). Electron app. Full audit not done.

Raw grep output: .scan_raw.txt (from ../scan.sh)
