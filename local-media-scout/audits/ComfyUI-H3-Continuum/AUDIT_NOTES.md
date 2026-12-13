# Audit: ComfyUI-H3-Continuum

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/ukr8b3g-cmyk/ComfyUI-H3-Continuum
- **version**: HEAD 907e728 (2026-12-03)
- **verdict**: clean
- **licence**: MIT
- **age**: created 2026-08-10, 174 commits, 3 authors (anonymous-looking handle)
- **ci**: no binaries
- **notes**: No outbound network. aiohttp = local ComfyUI routes (project/storage APIs). socket.gethostname() used only for a local lock file. tools/*runner.py talk to local ComfyUI (127.0.0.1 / 127.0.0.6) for author GPU tests. preview_override_signature.py compiles (does not exec) KJNodes source to verify a SHA-256-pinned code signature. requirements.txt empty. README links Comfy-Org HF (Hugging Face) weights for manual download.

Raw grep output: .scan_raw.txt (from ../scan.sh)
