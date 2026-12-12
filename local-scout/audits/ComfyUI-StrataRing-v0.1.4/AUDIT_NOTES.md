# ComfyUI-StrataRing v0.1.4: static audit 2026-12-12 (diff from v0.1.2)

- Repo: https://github.com/alexeyvolkoff/ComfyUI-StrataRing (created 2026-12-08). Tags v0.1.3 (2026-12-12 5:10 AM ET) and v0.1.4 (6:51 AM ET); HEAD fa694dc. Previous audit: v0.1.2 (clean).
- Changes since v0.1.2: exact-size 4 KB page-aligned host allocation pinned with cudaHostRegister (avoids power-of-two RAM inflation; falls back to PyTorch pinning, STRATARING_PIN_MODE=torch turns it off), a pinned-RAM release fix, four drag-and-drop starter workflows (Krea 2, two MiniMax-H3 BF16 workflows, Z-Image Turbo), README and licensing text.
- Licence: still Apache-2.0 (Community Edition). The README adds a commercial dual-licence offer for cloud and multi-tenant use; personal local use is unaffected. (Contact address omitted here.)
- Method: static read of git diff 03d7044..HEAD. Nothing was installed or run.

## Findings
- Python diff: only the CUDA runtime calls cudaHostRegister/cudaHostUnregister through torch.cuda.cudart(). No requests, urllib, socket, subprocess, eval/exec or base64 added.
- The four workflow JSON files contain only stock ComfyUI nodes plus StrataRingOffload; no URLs inside.
- Still no releases or binaries, no install hooks, no declared dependencies.

## Verdict: clean. A static audit is not a guarantee.
