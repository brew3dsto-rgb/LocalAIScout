# Static Security Audit — inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1

- **Repository:** https://huggingface.co/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1
- **Audited revision:** 4b7be7d3232236fc74177df93c1250bb34fa6d34
- **Audit date:** 2026-12-27
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of the file listing and downloaded non-weight files; no third-party code or install script was executed. Large weight files were not downloaded. Downloaded source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: clean

## Findings
- **Weights:** 26 BF16 safetensors shards and 6 GGUF files. No pickle, .bin, .pt, .pth or .ckpt files in the repository listing.
- **Network calls & telemetry:** No telemetry or unexpected network behavior found in the inspected files.
- **Install hooks & dependencies:** No setup.py, install scripts or dependency manifests.
- **Obfuscation & binaries:** No obfuscated payloads or prebuilt executables found.
- **Details:** Four Python helper modules (encoding_qwen4.py, processing_qwen4.py, qwen4_detector.py, tokenization_qwen4.py) implement chat encoding, multimodal processing, tool-call detection and tokenization. Config files reference them through auto_map. No network, telemetry, subprocess or dynamic-execution calls were found in them. tiktoken.model is plain text. GGUF files have SHA256SUMS. Download only the gguf/ folder for llama.cpp.
- **Offline first run:** Download only the needed GGUF files, then launch llama.cpp with local files and HF_HUB_OFFLINE=1.
