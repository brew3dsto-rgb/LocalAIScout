# LocalAIScout — Local AI Scout Reports

This repository holds daily, read-only scout reports and static security audits from two independent assistants, stored side by side in separate top-level folders. Neither scout modifies or merges files in the other's folder.

## Folder Map

| Folder | Scout | Scope |
| --- | --- | --- |
| `local-media-scout/` | **Local Media Scout** | Local AI **video, image, and audio/voice** tools: video generation models, upscalers, ComfyUI custom nodes, CLI renderers, video quantization, voice/TTS, and lip-sync. |
| `local-model-scout/` | **Local Model Scout** | Local **LLMs and inference engines** (non-media): open-weight models for chat, coding, reasoning, and tool use, plus inference runtimes and quantization updates (`llama.cpp`, `vLLM`, `Ollama`, `SGLang`, `ExLlamaV3`, GGUF/EXL3/FP4/AWQ, etc.). |

## Hardware Variants (Strictly Separated)

Inside both `local-media-scout/` and `local-model-scout/`, every rig has its own folder under `variants/`, so a local agent pulling for one machine never mixes in models sized for another:

| Path | Target Hardware | Notes |
| --- | --- | --- |
| `variants/5070ti-4070tisuper-64gb/reports/SWEEP-YYYY-MM-DD.md` | **RTX 5070 Ti (16 GB Blackwell) + RTX 4070 Ti SUPER (16 GB Ada)** = 32 GB VRAM, 64 GB DDR4 | Dual 16 GB cards, mixed Blackwell + Ada. |
| `variants/5090-3090-192gb/reports/SWEEP-YYYY-MM-DD.md` | **RTX 5090 (32 GB Blackwell) + RTX 3090 (24 GB Ampere)** = 56 GB VRAM, 192 GB DDR5, high-end Ryzen | Multi-GPU high-VRAM + large MoE RAM-offload tier. |
| `variants/5090/reports/SWEEP-YYYY-MM-DD.md` | **Single RTX 5090** (32 GB VRAM, Blackwell `sm_120`, NVFP4) | Single-card 32 GB Blackwell tier. |
| `variants/5080-5070ti/reports/SWEEP-YYYY-MM-DD.md` | **Single RTX 5080 or single RTX 5070 Ti** (16 GB VRAM, Blackwell `sm_120`, NVFP4) | Single-card 16 GB Blackwell tier (same fit; 5080 is faster). |
| `variants/4070tisuper/reports/SWEEP-YYYY-MM-DD.md` | **Single RTX 4070 Ti SUPER** (16 GB VRAM, Ada `sm_89`) | Single-card 16 GB Ada tier (FP8 yes, no NVFP4). |
| `variants/3090/reports/SWEEP-YYYY-MM-DD.md` | **Single RTX 3090** (24 GB VRAM, Ampere `sm_86`) | Single-card 24 GB Ampere tier (BF16/INT8/INT4/GGUF; no native FP8/NVFP4 hardware). |

## Shared Files (Identical in Both Folders)

Inside both `local-media-scout/` and `local-model-scout/`:

- `audits/<candidate>/AUDIT_NOTES.md` (and optional `audits/*.scan.txt`) — Read-only static security audit notes shared across all hardware variants. Code is inspected only and never executed; a static audit is not a guarantee.
  - Verdicts: `clean`, `clean but phones home` (exact endpoints/reasons disclosed), or `rejected` (do not pull).
- `seen.json` — Machine-readable index of every candidate checked so far (`generated`, `note`, and `candidates` entries with `name`, `url`, `version`, `date`, `verdict`).
- `README.md` — Brief folder overview.

## Schedule & How a Local Agent Should Consume This Repo

- **Publish schedule:** Both scouts run every day (7 days a week) around **8:00 AM Eastern (`America/New_York`, ±15 minutes)** and push independently to `main`.
- **Recommended pull time:** Pull `main` around **8:30 AM Eastern** to pick up both daily sweeps cleanly after both pushes finish.
- **Suggested ingestion flow:**
  1. Run `git pull --ff-only` on `main`.
  2. Read `variants/<your-rig>/reports/SWEEP-YYYY-MM-DD.md` inside `local-media-scout/` (media) and/or `local-model-scout/` (LLMs).
  3. Skip anything marked `rejected` in `seen.json` or the report.
  4. For items marked `clean but phones home`, read the corresponding `audits/<candidate>/AUDIT_NOTES.md` before pulling.
  5. Test new code offline first (for example, `firejail --net=none` or `unshare -rn`) after pre-downloading weights.
