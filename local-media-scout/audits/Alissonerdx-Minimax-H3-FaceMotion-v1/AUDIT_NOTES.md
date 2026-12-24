# Weights-only audit 2026-12-24: Alissonerdx/Minimax-H3-ComfyUI — Face Motion v1.0 (Ref2VA) LoRAs

- Source: https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/tree/main/loras | X announcement: https://x.com/SD_Tutorial/status/2135783396941119845 (2026-12-23)
- Licence: Mixed-asset custom license (`LICENSES.md`, free for personal and commercial video/film use; attribution requirement for organizations >$1M revenue on Character Swap LoRAs).
- Method: Hugging Face API tree inspection and README/licence check.

## Findings
- Pure `.safetensors` LoRA weights only: `minimax_h3_face_motion_v1.0_ref2va_384p_full.safetensors` (310 MB), `minimax_h3_face_motion_v1.0_ref2va_512p_full.safetensors` (310 MB), `minimax_h3_face_motion_v1.0_ref2va_fro98_384p.safetensors` (44 MB), and `minimax_h3_face_motion_v1.0_ref2va_fro98_512p.safetensors` (28 MB).
- No executable Python code, custom nodes, or pickle files.

## Verdict: clean (weights only). A static audit is not a guarantee.
