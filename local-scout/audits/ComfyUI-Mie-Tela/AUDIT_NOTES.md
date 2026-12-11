# ComfyUI-Mie-Tela 0.14.0: static audit 2026-12-11

- Repo: https://github.com/MieMieeeee/ComfyUI-Mie-Tela (created 2026-12-05; HEAD 46dd09d, 2026-12-10 10:40 PM ET; 103 stars)
- Licence: MIT in pyproject.toml; no LICENSE file in the repo.
- Author: GitHub account created 2020, 20 public repos, mostly ComfyUI node packs (ComfyUI-MieNodes, ComfyUI-Mie-H3-Engine, and others). Three commit authors.
- Release binaries: the plugin ships no binaries. It downloads the official tela release archives, which are CI-built by sfumato-ai.
- What it does: runs tela (FL2VA, Ref2VA, H3 Image) from ComfyUI nodes, with stacked acceleration LoRAs, a two-stage AV latent upscale (ComfyUI "MiniMax H3 Latent Upscale With Model" then a tela FL2VA refine pass), Ref2VA first/last-frame locks, and model residency.
- Method: static read only. Nothing was installed or run.

## Findings
- Network: install.py downloads the tela runtime with urllib from https://github.com/sfumato-ai/tela/releases/download/... and checks a pinned SHA-256. The pinned Linux v0.5.19 hashes (cu128 7fd1f117..., cu134 2e72f61a...) and v0.5.18 hashes match the official SHA256SUMS.txt.
  - When it downloads: on a fresh install when install.py runs (for example through ComfyUI Manager), and when "Update Tela" is clicked (runtime_node.py endpoints under /mie/tela/).
  - prestartup_script.py runs install.py with offline_only=True, so ComfyUI startup never downloads; it only unpacks a local archive if one was placed there.
  - Offline install is supported: put the official archive next to install.py.
- It can reuse an existing tela install through TELA_EXECUTABLE or TELA_HOME, but it only accepts versions listed in runtime_release.json (v0.4.8, v0.5.1, v0.5.8, v0.5.16, v0.5.18, v0.5.19).
- aiohttp is used only for local ComfyUI server routes.
- subprocess runs the downloaded tela binary and the ABI check worker. No shell=True.
- base64 decoding is for latent/preview payloads exchanged with the tela subprocess. JS ".exec" hits are regex matches.
- numpy save/load uses allow_pickle=False. No committed binaries or weights. No hidden model auto-downloads; models come from ComfyUI folders.
- The README links a Quark Drive mirror for offline packages. Don't use the mirror; use the official GitHub release.

## Verdict: clean but phones home. It contacts github.com (sfumato-ai/tela releases) to download the tela runtime on install or update, with SHA-256 pinning. Pointing it at an existing tela install, or installing offline, avoids the download. A static audit is not a guarantee.
