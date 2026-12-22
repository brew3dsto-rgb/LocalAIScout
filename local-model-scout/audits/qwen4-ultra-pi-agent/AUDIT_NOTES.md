# YanYunCY/qwen4-ultra-pi-agent (4e22e64, 2026-12-22) static audit

Static audit only: code was read on the box, never run. A static audit is not a guarantee.

**Verdict: clean** (documentation, SHA256 checksums, and local evaluation scripts only; model weights on Hugging Face are `.gguf` and `.basalt` files and do not require executing any repository script)

## Scope read
Shallow clone (`--depth 1`) at commit `4e22e64bf8e238f07f8c711d8f2b752b5212be23`. Listed all Python, shell, manifest, and binary/weight file extensions across the repository, grepped all `.py` and `.sh` files for `eval(`, `exec(`, `base64`, `subprocess`, `os.system`, `urllib`, `requests`, URLs, sockets, telemetry/analytics, `pickle`, `torch.load`, `curl`, and `wget`, and inspected `eval/bfcl/fetch_upstream.sh`. Cloned source deleted afterward.

## Checks
- **Dependencies / install hooks:** No `setup.py`, `pyproject.toml`, `install.py`, or package installation hooks. Evaluation scripts use Python standard library modules (`urllib.request`, `json`, `subprocess`, `hashlib`, `gzip`).
- **Prebuilt binaries / pickle weights:** Zero `.exe`, `.dll`, `.so`, `.dylib`, `.whl`, `.pkl`, `.pt`, or `.bin` files in the repository. Published weights live separately on Hugging Face as `.gguf` and `.basalt` packs with matching `SHA256SUMS-v5`.
- **Network at run time:** Inference evaluation scripts (`eval/bfcl/generate.py`, `eval/context/probe.py`, `eval/gpqa/run_gpqa_diamond.py`, `eval/humaneval/generate.py`, `eval/speed/measure-206.py`, `eval/speed/v4/rtx4060_bench.py`) send HTTP requests exclusively to local loopback endpoints (`http://127.0.0.1`). `eval/bfcl/fetch_upstream.sh` downloads pinned commit revisions of the Berkeley Function Calling Leaderboard dataset and AST checker from Hugging Face and GitHub and validates them against `upstream.sha256`.
- **Telemetry / analytics:** None.
- **Obfuscation / dynamic execution:** `eval/humaneval/score_wasi.py` uses `pickle` and `exec` strictly inside a WASI sandbox (explicitly asserting `file_denied` and `socket_denied`) to score HumanEval candidate solutions; `eval/bfcl/score.py` compiles the SHA256-verified upstream BFCL AST checker. No base64 blobs, no hidden payloads, and no script execution is needed to run the quantized weights.
