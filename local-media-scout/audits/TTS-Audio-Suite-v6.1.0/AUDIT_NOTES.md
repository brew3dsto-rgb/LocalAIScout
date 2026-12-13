# Audit: TTS-Audio-Suite v6.1.0 (2026-12-13)

Static audit only, partial: code was read on an isolated box, never run.

- Repo: https://github.com/diodiogod/TTS-Audio-Suite (HEAD 8ac86f8, 2026-12-12; v6.1.0 adds Hume AI TADA-1B / TADA-3B-ML voice cloning)
- Licence: MIT (GitHub shows NOASSERTION). Created 2025-08-06, about 1,300 stars, main author diodiogod.
- Release binaries: none attached to releases.

## Findings
- Size: about 2,500 files, 111 MB, 27 bundled engines. Too large for a reliable static pass in one sweep.
- install.py runs pip and can uninstall and reinstall PyTorch (download.pytorch.org index) in the ComfyUI environment, plus git+https installs. Risky for a shared ComfyUI with a tuned cu128+ torch.
- requirements.txt is almost entirely unpinned and pulls wandb (cloud logging client), modelscope, bitsandbytes and many others.
- Pickle files are bundled in the repo (engines/rvc/impl/lib/mixer.ckpt, rvc training mute .pt, index_tts wav2vec2bert_stats.pt).
- Engines download models from Hugging Face / ModelScope on demand.

## Verdict: rejected (for now)
Install script mutates PyTorch, unpinned deps including wandb, bundled pickle files, and too large to audit properly. Revisit only for a single engine (TADA) in an isolated venv.
