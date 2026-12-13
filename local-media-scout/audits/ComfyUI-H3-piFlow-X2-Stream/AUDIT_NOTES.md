# Audit: ComfyUI-H3-piFlow-X2-Stream

Audited 2026-12-06 on the box (static review only; no code executed).

- **url**: https://github.com/sepiablue-ai/ComfyUI-H3-piFlow-X2-Stream
- **version**: HEAD 14d0c4c (2026-11-23)
- **verdict**: clean but phones home
- **licence**: GPL-3.0
- **age**: created 2026-11-23, 18 commits same day, 1 author, ~9 stars
- **ci**: none
- **notes**: Bundle installer, not a node: setup.py downloads pinned-commit zips from codeload.github.com (sepiablue-ai/ComfyUI-H3-X2-Stream, Lakonik/ComfyUI-piFlow), SHA-checked Spark-H3 release zips from github.com/zechengtang, Comfy-Org HF (Hugging Face) weights, then runs pip and each downloaded pack install.py. The downloaded packs (H3-X2-Stream, Spark-H3) were NOT audited. Author sep_is_heim reports tela was not faster than this on a 12GB card.

Raw grep output: .scan_raw.txt (from ../scan.sh)
