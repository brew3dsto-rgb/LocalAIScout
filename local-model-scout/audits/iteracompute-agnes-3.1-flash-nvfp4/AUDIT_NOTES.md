# Static Security Audit — `IteraCompute/Agnes-3.1-Flash-NVFP4`

- **Repository:** https://huggingface.co/IteraCompute/Agnes-3.1-Flash-NVFP4
- **Audited revision:** `431dbed5e70d8793cf12282fd8271d5113ed4a97`
- **Audit date:** 2027-01-01 (America/New_York)
- **Licence:** Apache 2.0
- **Method:** Read-only static inspection of a shallow clone, with large LFS files left as pointers. Large weights and media were checked by file manifest only. No third-party code or install script was executed. Cloned source was deleted after inspection. **A static audit is not a guarantee.**

## Verdict: `clean`

## Findings
- **Weights:** Eleven safetensors shards; no pickle weights. The tokenizer reads a local tiktoken vocabulary file.
- **Custom code:** The configuration uses auto_map. The quickstart requires --trust-remote-code and the bundled vLLM plugin through PYTHONPATH. Bundled modules implement configuration, modeling, encoding, tokenization and image/video processing.
- **Plugin:** The vLLM general-plugin entry point maps this checkpoint to vLLM's built-in implementation. It loads automatically when its directory is on PYTHONPATH; enable it only for the process serving this checkpoint.
- **Network calls & telemetry:** Scans of the Python modules found no HTTP clients, sockets, subprocesses or telemetry.
- **Install hooks & dependencies:** No install script or dependency manifest was found; the plugin loads without installation.
- **Obfuscation & binaries:** No dynamic eval/exec, encoded executable payloads or prebuilt executables were found. The large modeling module was reviewed largely through pattern and syntax-tree scans.
