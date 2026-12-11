# ComfyUI-PlagueKind-Nodes v1.7.0 to v1.7.4: diff audit 2026-12-11

- Repo: https://github.com/PlagueKind/ComfyUI-PlagueKind-Nodes (MIT). v1.6.10 (f30339e) was audited clean earlier.
- Checked: f30339e..6f143cb (v1.7.4, 2026-12-10 9:33 PM ET). 7 files, about 1.3k lines added, all in ComfyUI-H3-SLA-Attention plus README/pyproject.
- Changes: v1.7.0 adds a spark engine (compiled sol_attn kernel plus Spark-Attn key grouping), memory-bounded score selection, a streaming sparse path for long/high-res videos, and a fix for the triton tail_correction fallback. v1.7.1 to v1.7.4 rework reference protection into Heavy / Light / Off (default Off) and add the tau dial.
- Full scan of the tree at 6f143cb: network hits are only aiohttp web route handlers (local ComfyUI server) and the word "socket" in a comment. URLs are GitHub credit links. torch.load uses weights_only=True. The only eval is net.eval(). No install hooks, no binaries, no pickle weights.
- Diff scan: no added URLs, downloads, subprocess, eval/exec, base64 or pickle loads.

## Verdict: clean. A static audit is not a guarantee.
