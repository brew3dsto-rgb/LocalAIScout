# Static security audit — VDOTpp

- **Audited:** 2027-01-02
- **Source:** https://huggingface.co/yutongwang1012/VDOTpp (revision 8fe5cd1)
- **Licence:** Apache-2.0.
- **Repository age and author history:** Model repository created 2027-01-01; publisher Hugging Face account created 2023-07-19, with 4 public models.
- **Release binaries / CI:** Model repository; no release binaries or continuous integration workflows.
- **Install scripts and dependencies:** No code, installer or dependency files.
- **Findings:** Three distilled Wan 2.1 checkpoints for text-to-video, image-to-video and video control, sized 28.58 GB, 32.79 GB and 34.68 GB. All are published only as .pt files; no safetensors versions. No runtime code, network calls or obfuscation in the repository files. Only metadata and storage pointers were read; weights were not downloaded or inspected internally.
- **Matching tiers:** none

## Verdict: rejected

Rejected for this sweep because only .pt weights are provided and each exceeds the VRAM of every single card considered. A conversion to safetensors in an isolated environment would be needed before testing.
Code and model metadata were inspected statically; nothing was installed or run. A static audit is not a guarantee. First run: firejail --net=none or unshare -rn (no sudo needed).
