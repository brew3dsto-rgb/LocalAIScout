# Audit: Comfyui-talkinghead

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/knishika62/Comfyui-talkinghead
- **version**: 18f16da (2026-11-29)
- **verdict**: rejected
- **licence**: MIT
- **age**: 2 commits, 1 author
- **ci**: none
- **notes**: Runtime urlretrieve of kokoro-onnx model files from GitHub releases with no hash check; unpinned deps (mediapipe, librosa, kokoro-onnx); thin wrapper over Ampixa/talkinghead. Posted by @SD_Tutorial.

Raw grep output: .scan_raw.txt (from ../scan.sh)
