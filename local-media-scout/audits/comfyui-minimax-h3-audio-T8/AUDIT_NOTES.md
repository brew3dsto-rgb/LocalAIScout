# Audit: T8mars/comfyui-minimax-h3-audio-T8 v1.112.0 / v1.113.0 (2026-12-21)

Static audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo:** https://github.com/T8mars/comfyui-minimax-h3-audio-T8 (HEAD `6e71cd6`, v1.113.0 released 2026-12-21 4:30 AM ET; v1.112.0 2026-12-20 4:17 PM ET)
- **Licence:** GPL-3.0-or-later
- **Repo age / author:** created 2026-08-05, 1,336 stars
- **Release assets:** zip archives attached to releases (not stated as CI-built)
- **Size:** about 206 MB checkout, 3,064 Python files including several vendored third-party projects

## Findings
- **Changes:** v1.112.0 adds audio-span preservation, reference outpainting and Director reshoots; v1.113.0 adds acceleration benchmark tools, two-pass recovery and quantization diagnostics.
- **Hidden auto-download:** vendored `h3_t8/vendor/vretoucher_upstream/model/network_vrt_pair_qkv_video_fuse.py` downloads a pickle `.pth` SpyNet model from `github.com/JingyunLiang/VRT/releases` with `requests.get` when the local file is missing, then loads it with `torch.load` without `weights_only`.
- **Pickle loads:** `motion_recovery_advanced.py` uses `torch.load(..., weights_only=False)` on window-bank files; vendored FlashVSR and VRT pipelines also call `torch.load` without `weights_only`.
- **Dynamic execution:** `h3_ltx_adapter_runtime.py` runs adapter source files with `exec(compile(...))`.
- **Network / remote prompts:** optional prompt provider defaults to `api.openai.com` (Context IR) or local `127.0.0.1` endpoints; helper scripts in `tools/` fetch source archives from `codeload.github.com`. Optional integrations shell out to Topaz and DLSS helper programs (Windows-oriented).
- Dependencies are broad (`transformers`, `diffusers`, `peft`, `accelerate`, ...).

## Verdict: rejected
Unsafe pickle loading (including a hidden auto-download of a `.pth` file) and runtime `exec` of source files. Not reported.
