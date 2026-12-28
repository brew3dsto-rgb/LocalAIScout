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

---

# Static security audit — anyMODE/minimax-h3-fl2va-turbo-8step v3.6

- **Audited:** 2026-12-28
- **Source:** https://huggingface.co/anyMODE/minimax-h3-fl2va-turbo-8step (revision 02bef7d)
- **Licence:** MiniMax-H3 Community License.
- **Repository age and author history:** Model repository created 2026-12-21; publisher account created 2024-01-01, 22 public models.
- **Release binaries / CI:** No release binaries; model weights only.
- **Install scripts and dependencies:** No install scripts or dependencies.
- **Findings:** Weights-only repository; all model files are safetensors, with no executable code. Hugging Face scan shows no issues.
- **Scope of scan:** Network clients and hard-coded URLs, telemetry, install-time scripts, obfuscation and dynamic execution, dependencies, automatic downloads, and weight formats.
- **Matching tiers:** 5070ti-4070tisuper-64gb, 5090-3090-96gb, 5090, 5080-5070ti, 4070tisuper, 3090

## Verdict: clean

Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
