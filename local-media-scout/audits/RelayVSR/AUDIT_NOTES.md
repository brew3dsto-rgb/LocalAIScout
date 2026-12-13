# Audit: RelayVSR
(VSR = video super-resolution; RelayVSR does streaming 4× video super-resolution.)

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/kopperx/RelayVSR
- **version**: HEAD df964c5 (2026-11-20)
- **verdict**: clean
- **licence**: Apache-2.0
- **age**: created 2026-09-29, 20 commits, 4 authors, ~409 stars
- **ci**: none
- **notes**: Reference CLI. No network calls in code; weights fetched manually (hf download kopper/RelayVSR). safetensors only.

Raw grep output: .scan_raw.txt (from ../scan.sh)
