# zechengtang/Spark-H3 (ComfyUI Spark-H3 v0.2.1): static audit 2026-12-12

- Repo: https://github.com/zechengtang/Spark-H3 (created 2026-09-15; 225 commits; 230 stars; Apache-2.0). Release comfyui-v0.2.1 published 2026-12-11 10:54 PM ET. X posts: https://x.com/Jtmatio/status/2131736830043435496 (2026-12-12 8:04 AM ET), https://x.com/sep_is_heim/status/2131589555807760591 (2026-12-11 10:18 PM ET).
- Author: GitHub user zechengtang, account created 2020-08-19, 9 public repos, 18 followers. 178 of 225 commits are theirs; other contributors are small (yuanhe 15, RyanLee 14, swqa7697 4). The repo is a bundle: MiniMax-H3 pipeline code, sparse-attention kernels (Spark = block-sparse attention, Sol = a second sparse-attention method), ComfyUI nodes and a ComfyUI installer.
- What v0.2.1 does: fixes a missing-argument error on ComfyUI 0.48.x (core ComfyUI 0.48.0 now ships its own Spark attention), defaults Ref2VA to a joint-video sparse scope, fixes Windows portable install, accepts HyperFlow H3 Flash.
- Release binaries: ComfyUI-Spark-H3-0.2.1-linux-x86_64-sm120-cu130.zip and -sm89-cu130.zip (and sm86 and Windows builds) plus SHA256SUMS.txt. These are NOT built by CI: the repo's only workflows are deploy-blog and publish-comfy-registry. They appear to be uploaded by the author.
- Method: static read; scan.sh output in Spark-H3.scan.txt. Nothing was installed or run.

## Findings
- Python nodes and attention code (comfyui_nodes.py, comfyui_backend.py, h3_sparse_attention, sol_attn): no network, subprocess, eval/exec or base64.
- PHONES HOME at install only: comfyui/install.py asks https://api.github.com/repos/zechengtang/Spark-H3/releases/tags/<tag>, downloads the matching release .zip from github.com and pip-installs the wheel inside it; it can also pip-install comfy-kitchen==<version> (official Comfy-Org package) when replacing an older patched copy. No SHA-256 check was found in install.py for the downloaded archive. A matching wheel placed in a local wheelhouse/ folder is used instead of downloading.
- The installer requires PyTorch built for CUDA 13.0 or newer (it raises an error otherwise). The prebuilt wheels target cu130.
- kernel_builder.py can build the native kernel from source (needs a CUDA compiler).
- torch.load calls are in benchmark scripts only (some with weights_only=False); not part of the node.
- tools/ and scripts/ contain dev-only scripts that call localhost ComfyUI and README sample scripts that call a hosted API; they are not loaded by the nodes.
- Requirements are unpinned lower bounds (torch>=2.4, diffusers>=0.41...). No typosquats seen.

## Verdict: clean but phones home (installer contacts api.github.com and github.com for a non-CI-built wheel; no checksum check). A static audit is not a guarantee.
