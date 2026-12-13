# MTVEdit-H3 (ComfyUI copy by Stableyogi, original by lovartai): static audit 2026-12-12

- Sources: https://huggingface.co/Stableyogi/MTVEdit-H3-ComfyUI (created 2026-12-11 1:04 PM ET, 30 downloads) is a conversion of https://huggingface.co/lovartai/MTVEdit-H3 (original created 2026-11-20, updated 2026-11-24). X post: https://x.com/Phantom_202601/status/2131548453109170454 (2026-12-11 7:35 PM ET).
- Licence: "other" = MiniMax-H3 community licence agreement (both repos point to the MiniMax-H3 licence).
- What it is: a Ref2VA LoRA (low-rank adaptation) for multi-round video editing: it keeps quality steadier when the same clip is edited several times in a row. The companion VAE (video decoder) fine-tune is lovartai/H3-VAE-MT. The ComfyUI copy is one 361 MB BF16 file for a normal LoRA loader at strength 1.0.
- Authors: lovartai is a company account (original). Stableyogi is a Hugging Face user with 112 models and 140 followers who republishes converted weights; the conversion is third-party and "nothing was retrained" per the card.
- Method: only the safetensors header of the ComfyUI copy was read (HTTP range request). Not downloaded or loaded.

## Findings
- Files: README.md and one .safetensors. No code, no pickle.
- Header: 450 tensors (F32 x150 alpha scalars, BF16 x300), standard ComfyUI LoRA key layout. Metadata contains training settings and one internal training-machine path string from the original authors (harmless text).
- The card links to an external "workflow and guide" redirect on forgebun.com. Not followed; treat as untrusted.

## Verdict: clean (weights metadata only). A static audit is not a guarantee.
