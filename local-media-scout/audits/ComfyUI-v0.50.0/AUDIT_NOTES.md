# Release audit 2026-12-24: Comfy-Org/ComfyUI v0.50.0

- Repo: https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.50.0 (published 2026-12-23T23:44:35Z)
- Licence: GPL-3.0
- Method: GitHub release changelog and PR review for core local inference changes (CI-built release tag).

## Findings
- Core local inference highlights: resident quantized weights GEMM optimization (#17861), MiniMax-H3 stills full tile-row batching (#18572), ForecastCache (#18626), Muse-Glimmer-1.5-30B native text encoder & generation (#18589), Kandinsky ImageSR 2.0 (#18511), DFlash M8/M16 decoding for Qwen (#18078), `transformers` removed in favor of `tokenizers` (#18481), `comfy-kitchen` 0.2.45 (#18635).
- Partner API nodes are also updated in this release but remain strictly opt-in and inactive unless explicitly added to a graph with API credentials.

## Verdict: clean (official tagged core release; partner API nodes are opt-in only). A static audit is not a guarantee.
