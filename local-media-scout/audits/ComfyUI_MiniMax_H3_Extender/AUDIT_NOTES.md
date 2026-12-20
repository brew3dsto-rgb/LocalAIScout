# ComfyUI_MiniMax_H3_Extender 3.2.1: static audit 2026-12-17

- Repo: https://github.com/tritant/ComfyUI_MiniMax_H3_Extender (Apache-2.0). Repo created 2026-08-15; author account since 2015 with 35 public repos; 259 of about 263 commits by the author. 420 stars.
- Version audited: 3.2.1 (7e65c00, 2026-12-15 9:24 PM ET; "fix flash at the seams"). 3.2.0 (2026-12-15 8:50 PM ET) added FaceRefine. No release binaries (pure Python + JS node pack).
- What it does: long MiniMax-H3 (H3) videos built from sequential clips with motion context; 3.2.1 adds motion-aware seam correction (local brightness, colour and saturation smoothing over the first 12 frames of each continuation) to remove flashes at clip joins. 3.2.0 FaceRefine detects and re-samples up to 32 faces per shot with the loaded H3 model; RelayVSR final upscale.
- Method: static read of about 30,700 lines of Python plus web JS. Nothing was installed or run.

## Findings
- Hidden auto-download 1 (FaceRefine): if face_yolov8m.pt is not already in models/ultralytics, it downloads it from huggingface.co/Bingsu/adetailer (a widely used face-detector repo). No hash pin. This is a pickle-based Ultralytics .pt file loaded by the ultralytics package (full pickle load), so it is the main residual risk.
- Hidden auto-download 2 (RelayVSR final pass): missing RelayVSR weights are fetched from huggingface.co/Comfy-Org/RelayVSR through huggingface_hub (safetensors).
- No telemetry, analytics, eval/exec, base64 payloads or obfuscated code. subprocess calls run local ffmpeg/ffprobe for video I/O. The aiohttp routes are local ComfyUI endpoints for project, reference and media handling; the media route checks ids before serving files.
- torch.load calls use weights_only=True (cached latents written by the node itself).
- requirements.txt is unpinned (imageio-ffmpeg, huggingface-hub, ultralytics, scipy, scenedetect>=0.6.4); all are well-known packages, no typosquats seen. No setup.py or install hooks.
- The bundled .zip is a text-only agent skill (SKILL.md, prompt references, icon); nothing executable.

## Verdict: clean but phones home (first-use downloads of the face detector from huggingface.co/Bingsu/adetailer and RelayVSR weights from huggingface.co/Comfy-Org/RelayVSR). A static audit is not a guarantee.
