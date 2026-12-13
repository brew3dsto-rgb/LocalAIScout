# Audit: ComfyUI-RelayVSR-Chunked
(VSR = video super-resolution; RelayVSR does streaming 4× video super-resolution.)

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/codeslop55/ComfyUI-RelayVSR-Chunked
- **version**: f1fca7c (2026-11-20)
- **verdict**: rejected
- **licence**: none
- **age**: 1 commit, 1 author, 2 stars
- **ci**: none
- **notes**: No licence file; single-commit throwaway account. Code itself showed no network beyond optional HF (Hugging Face) download of kopper/RelayVSR. Its VRAM table is labelled "starting points, NOT measured limits".

Raw grep output: .scan_raw.txt (from ../scan.sh)
