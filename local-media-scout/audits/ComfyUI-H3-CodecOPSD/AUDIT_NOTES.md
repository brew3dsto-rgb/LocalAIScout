# Audit: ComfyUI-H3-CodecOPSD

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/DrakenZA/ComfyUI-H3-CodecOPSD
- **version**: HEAD 3359a80 (2026-11-29)
- **verdict**: clean but phones home
- **licence**: CodecOPSD License (research use free; commercial needs licence)
- **age**: created 2026-11-28, 7 commits, 1 author, 0 stars
- **ci**: none; depends on a binary wheel uploaded by hand (author Kiteretsu77, not github-actions)
- **notes**: Install-time: requirements.txt pulls codecopsd_codec-0.1.0 binary wheel from github.com/Kiteretsu77/CodecOPSD releases (manually uploaded, not built by CI (automated build); contains patched FFmpeg) and imageio-ffmpeg==0.7.0. Runtime: no network; subprocess runs bundled ffmpeg to x264-encode refs. Prefer tela --ref-tokens codec, which builds the same gazer in CI.

Raw grep output: .scan_raw.txt (from ../scan.sh)
