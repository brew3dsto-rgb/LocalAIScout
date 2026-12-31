# Static Security Audit — OraLLMCompress/ora-vllm

- **Repository:** https://github.com/OraLLMCompress/ora-vllm
- **Audited revision:** c9b6a36df3f344bd2e96f0b7f8fdb0da6e8b6131 (v0.1.1)
- **Audit date:** 2026-12-31 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of a shallow clone; no third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Network calls & telemetry:** Passing a Hugging Face repository ID as the base model downloads it with snapshot_download; local directories are used directly. The optional example download script fetches pinned Hugging Face revisions, and the optional speed example calls a user-specified local server. No telemetry was found.
- **Install hooks & dependencies:** Standard setuptools build with no custom install hook. Installing the package registers a vLLM general plugin that vLLM loads automatically. Dependencies are mostly unpinned or use version ranges (torch, humming-kernels, numpy, safetensors, gguf, cuda-bindings, filelock, and optional vLLM >=0.36.0,<0.37). Pin them in a separate environment.
- **Compilation:** First launch JIT-compiles a C++ launcher with a local C++20 compiler and CUDA headers; CUDA kernels are compiled through NVRTC from the humming-kernels dependency, which ships a prebuilt compiler. The serving CLI starts vLLM as a subprocess. A libc call is used to atomically swap packed output directories.
- **Remote code:** The loader passes through the caller-selected trust_remote_code setting; packing reads configuration with remote code disabled.
- **Obfuscation & binaries:** No obfuscated payloads, prebuilt executables or pickle weights were found in the repository. It loads GGUF and safetensors weights.
- **Publishing:** GitHub release assets are absent. CI actions are pinned to commit hashes, and PyPI publishing uses OIDC. The published PyPI packages were not compared byte-for-byte with this commit.
- **Caveat:** This is a first-day 0.1.x release; performance figures are the publisher's own.
