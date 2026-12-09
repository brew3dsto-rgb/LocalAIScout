# Audit: ComfyUI-piFlow

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/Lakonik/ComfyUI-piFlow
- **version**: 1.4.3 (f259c78, 2026-12-02)
- **verdict**: clean
- **licence**: Apache-2.0
- **age**: created 2025-11-07, 82 commits, 3 authors (Hansheng Chen, Stanford)
- **ci**: no binaries
- **notes**: No network, no eval/exec, no install hooks. 1.4.3 adds pi-H3 1.5 workflows. Weights: Lakonik/pi-H3 on HF (Hugging Face), all safetensors (licence: other, see card). Kijai pi-H3 1.5 LoRAs (low-rank adaptations) at Kijai/MiniMax-H3_comfy/loras/pi-H3 are safetensors.

Raw grep output: .scan_raw.txt (from ../scan.sh)
