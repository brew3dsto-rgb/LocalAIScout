# ComfyUI-SparkStreamer (AndreiB180) + alibabagroup/SparkStreamer-H3-33B: static audit 2026-12-13

Static audit only: code was read on an isolated box, never run. A static audit is not a guarantee.

- Node repo: https://github.com/AndreiB180/ComfyUI-SparkStreamer (created 2026-12-04, one commit 353b302, 1 star, Apache-2.0, 996 lines of Python). It only drives the separate SparkDiffusion code (https://github.com/AlibabaResearch/SparkDiffusion, not audited) by launching it as a subprocess.
- Weights: https://huggingface.co/alibabagroup/SparkStreamer-H3-33B-158F-4Step-FP8 (created 2026-12-04, modified 2026-12-11): 12 safetensors files (55.9 GB) plus adapter.pt (8.3 GB) and ema.pt (16.6 GB), which are pickle-format PyTorch files.
- Hardware: the README says this 33B release has no single-GPU version; it was tested on 8x 80 GB A100 (native backend) and 4 GPUs for vLLM-Omni. Does not fit any consumer-card tier here.

## Findings
- Node code: no network calls, no URLs; the only risk is subprocess.Popen of a user-configured Python and repo path with an environment copy (expected for this design).
- Weights repo contains two pickle .pt files (24.9 GB): only load with weights_only=True or skip.

## Verdict: skipped (needs 4-8 data-centre 80 GB GPUs). Node itself: clean.
