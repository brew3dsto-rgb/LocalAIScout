# zuanfilm/Zuanfilm-Emulsion v1.0.0: static audit 2026-12-23

- Repo: https://github.com/zuanfilm/Zuanfilm-Emulsion (HEAD checked 2026-12-23; v1.0.0)
- X announcement: https://x.com/SD_Tutorial/status/2135443468671738346 (2026-12-22)
- Licence: Custom `LicenseRef-APACHE-2.0NC-1.0` (Apache-2.0 with APACHE2.0NC-1.0 Supplemental Terms in `LICENSE`; review before any commercial use).
- Release binaries: none. Pure Python + ComfyUI frontend JS, no compiled binaries.
- What it does: ComfyUI latent-space photographic film-emulsion rendering node (60 film emulsions, 550 built-in movie descriptors, Soft Focus, latent Texture) operating in the connected VAE's latent space during sampling. Host-tested on MiniMax H3 Image, FLUX.2 Klein, Qwen Image 2.1, Ideogram 4.6, and others.
- Method: static read only. Nothing was installed or run.

## Findings
- Network calls: zero in Python and JS source (`socket` hits in grep are only docstrings/comments referring to ComfyUI node input/output sockets).
- Install-time scripts: none (standard `pyproject.toml` + `requirements.txt`, no `setup.py` hooks).
- Obfuscation / exec / eval / base64 / subprocess: none.
- Weights / pickle: none (pure math/descriptor JSON atlases; no `torch.load` or `pickle`).

## Verdict: clean. A static audit is not a guarantee.
