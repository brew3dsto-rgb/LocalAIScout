# Static Security Audit: anyMODE/minimax-h3-fl2va-turbo-8step (Weights Only)

- **Source:** https://huggingface.co/anyMODE/minimax-h3-fl2va-turbo-8step
- **Revision:** `bb4f596c9eb1c1cc6cd59fb2ac2f48b2ebfa9053` (created and updated 2026-12-21)
- **Licence:** No explicit licence field set on the Hugging Face model card (derivative of MiniMax-H3 FL2VA).
- **Files verified (all `.safetensors`, zero pickle files):**
  - `minimax_h3_8step_turbo_v2.2_self_distill_soup_a115_full.safetensors` (677 MB)
  - `minimax_h3_8step_turbo_v2_full_quality.safetensors` (677 MB)
  - `minimax_h3_8step_turbo_v2_motion_soup_compact.safetensors` (156 MB)
  - `minimax_h3_8step_turbo_v1.0a_lora_stacking.safetensors` (321 MB)
  - `minimax_h3_video_vae_degrid_r4_fp16.safetensors`
- **Static findings:** No executable code, no `setup.py`, no `.pt`/`.ckpt`/`.bin` pickle files.
- **Verdict:** **clean** (weights only)
- **Note:** A static audit is not a guarantee. Load weights in an offline ComfyUI session (`unshare -rn` or `firejail --net=none`).
