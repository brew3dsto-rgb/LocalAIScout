# INTERPRETIC/gala-6-vllm HEAD 7ed746a (2026-12-11 4:33 AM ET) static audit

Static audit only: code was read on the box, never run. A static audit is not a guarantee.

**Verdict: clean** (with caveats below)

## What it is
Apache-2.0 vLLM patch set that adds a compressed-KV-cache layout (GALA-6, a long-context edition of Inkling 2 Mini) for RTX 5090 (sm_120, patches/rtx5090, on vLLM v0.35.0) and RTX 3090 (sm_86, patches/rtx3090). Repo created 2026-12-11, 0 stars, one publisher. About 75 KB repo size: README, two shell scripts, 17 Python files (about 12,000 lines of Triton/PyTorch kernels and model code copied from vLLM with edits).

## Checks
- **Prebuilt binaries / pickle / archives in repo:** none (text files only; no .so, .pyc, .bin, .whl).
- **Install hooks:** none. The only scripts are apply_patches.sh (copies patch files over vLLM's inkling2 model files after backing them up, then runs py_compile; has a --restore mode) and demo_serve.sh (builds a vllm serve command; optional --docker mode mounts the patches read-only into the stock vllm/vllm-openai:v0.35.0 image).
- **Network / process / obfuscation in the patches:** a grep of all patch files for requests, urllib, socket, http, subprocess, os.system, eval/exec, __import__, pickle, marshal, base64, ctypes, torch.load and trust_remote_code found nothing. Imports are vllm, torch, triton, flashinfer, numpy, regex and the standard library only.
- **Weights repos:** InterpreticAI/GALA-6-NVFP4 (19.7 GB) and GALA-6-W4A16-GPTQ (17.4 GB) hold safetensors, JSON, a tokenizer and a SHA256SUMS file; no pickle, no .py.

## Caveats
- The roughly 12,000 lines of kernel code were pattern-checked, not read line by line. Kernel correctness and the quoted speed and quality numbers were not reproduced.
- demo_serve.sh defaults to HOST=0.0.0.0. Always pass an explicit loopback host (it accepts extra vllm flags, e.g. --host 127.0.0.1) unless you want the server on your LAN.
- The RTX 3090 path requires a third-party "HyperInkling SM86" vLLM build (github.com/Pento95/HyperInkling, vLLM 0.34.0rc1) because the stock image will not work. That repo was NOT audited here, so the 3090 path is not recommended until it is.
- Only the RTX 5090 path (stock vLLM image plus read-only patch mounts) is covered by this audit's clean verdict.
