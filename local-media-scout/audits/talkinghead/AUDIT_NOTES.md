# Audit: talkinghead

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/Ampixa/talkinghead
- **version**: HEAD 973b8d4 (2026-11-30)
- **verdict**: clean but phones home
- **licence**: Apache-2.0 (code and HF (Hugging Face) weights)
- **age**: created 2026-11-27, 120 commits in 4 days, 1 author
- **ci**: none
- **notes**: Phones home: snapshot_download from HF ampixa/talkinghead at pinned revision on first use. Browser demo loads pyodide/mp4-muxer from cdn.jsdelivr.net (web demo only). Weights include pickle .pt/.pth loaded with torch.load(weights_only=True) - use torch>=2.10 (CVE-2026-24747) or convert. Photo+audio talking head, not lip-sync of an existing H3 clip.

Raw grep output: .scan_raw.txt (from ../scan.sh)
