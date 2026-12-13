# DopeRef (CCP6/DopeRef on Hugging Face): static audit 2026-12-12

- Source: https://huggingface.co/CCP6/DopeRef (created 2026-12-10 2:48 AM ET; last modified 2026-12-12 12:24 AM ET; not gated; 5.5k downloads). X post: https://x.com/mapte_fireball/status/2131650547132600702 (2026-12-12 2:21 AM ET).
- Author: Hugging Face account "Dopamine" (CCP6), 30 models, 22 datasets, 40 followers, Pro account. No GitHub repo, no code, no custom ComfyUI node.
- Licence: "other". The card says to follow the original MiniMax-H3 licence and terms of use (the base checkpoints are Comfy-Org's pruned FL2VA and Ref2VA).
- What it is: a hybrid of the MiniMax-H3 FL2VA (first/last-frame-to-video-and-audio) and Ref2VA (reference-to-video-and-audio) models. FL2VA blocks 0-24 are kept for clean motion; Ref2VA token refiner, condition projection and AdaLN (adaptive layer norm) on blocks 25-49 plus a sparse blend of attention on blocks 35-49 are merged in. The aim is less fast-motion ghosting and "cellophane" creases while keeping the picture and video reference tags.
- Files: minimax_h3_DopeRef_lora_diff.safetensors (3.95 GB, 99 tensors, loaded with ComfyUI's built-in LoraLoaderModelOnly at 1.0 on top of pruned FL2VA INT8 convrot or BF16); a 6.31 GB FP16 version of the same; standalone merged checkpoints (INT8 convrot 20.97 GB, BF16 40.2 GB); a recipe JSON; comparison clips.
- Method: only the safetensors header of the 3.95 GB LoRA was read (HTTP range request, about 13 KB). Weights were not downloaded or loaded.

## Findings
- Every file is .safetensors, .json, .md, .mp4 or .jpg. No pickle (.pt/.ckpt/.bin), no code, no custom nodes.
- Header: 99 tensors named diffusion_model.blocks.N...diff (ComfyUI native diff-LoRA format); dtypes F8_E5M2 x30, BF16 x19, F16 x50. Metadata holds only merge-recipe text.
- The recipe JSON is plain merge rules (blend amounts per tensor family).
- Not verified: the merged weights themselves, and whether tela's LoRA loader accepts this diff-style LoRA (the card documents ComfyUI only).

## Verdict: clean (weights metadata only). A static audit is not a guarantee.
