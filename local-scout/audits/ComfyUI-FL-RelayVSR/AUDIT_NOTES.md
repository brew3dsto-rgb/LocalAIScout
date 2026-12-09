# Audit: ComfyUI-FL-RelayVSR
(VSR = video super-resolution; RelayVSR does streaming 4× video super-resolution.)

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/filliptm/ComfyUI-FL-RelayVSR
- **version**: HEAD 7f54237 (2026-11-05)
- **verdict**: clean but phones home
- **licence**: Apache-2.0 (wrapper); RelayVSR code+weights Apache-2.0
- **age**: wrapper 1 commit (author filliptm has many ComfyUI packs); upstream kopperx/RelayVSR created 2026-09-29, 20 commits, 4 authors
- **ci**: no binaries
- **notes**: Phones home: modules/downloader.py hf_hub_download from huggingface.co repo kopper/RelayVSR at a pinned revision when wan.safetensors (10 GB) / flash.safetensors (128 MB) are missing; node input download_if_missing defaults to True and only fires when the node executes. Pre-place files in models/RelayVSR and set download_if_missing=False to stay offline. Weights are safetensors. requirements unpinned (diffusers>=0.37.1, accelerate, huggingface_hub). Upstream kopperx/RelayVSR has no runtime network (README demo URLs only).

Raw grep output: .scan_raw.txt (from ../scan.sh)
