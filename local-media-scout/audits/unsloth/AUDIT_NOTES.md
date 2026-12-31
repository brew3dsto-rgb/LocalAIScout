# Audit: unslothai/unsloth v0.1.944-beta, Unsloth Creative Studio (2026-12-31)

Static read only; no code was run. **Scoped audit:** the repo has about 12,000 source files, so this review covered the network surface of the Studio backend, the installer, the desktop updater and the media (image/video/audio) inference paths, not every file. A static audit is not a guarantee.

- **Repo:** https://github.com/unslothai/unsloth, tag v0.1.944-beta (286bf61, released 2026-12-30 8:15 AM ET). Created 2023-11; about 86,000 stars; long, very active history from the Unsloth team.
- **Licence:** Apache-2.0 for the core library; the `studio/` folder carries AGPL-3.0.
- **Release binaries:** desktop builds (Linux AppImage / .deb, macOS, Windows) are built by GitHub Actions (`release-desktop.yml`); the desktop updater manifest is signed (minisign public key in `tauri.conf.json`).
- **What it is:** a local desktop/web app that now bundles image, video (MiniMax-H3, LTX-2.5, LTX-2.3, Wan, HunyuanVideo-1.5, Cosmos 3), music, voice cloning / text-to-speech and chat in one interface, with RAM streaming so large video models run on 8–16 GB cards.
- **Phones home (exactly):**
  - Desktop updater: fetches `https://github.com/unslothai/unsloth/releases/latest/download/latest.json` to check for updates.
  - Update status: reads `https://pypi.org/pypi/unsloth/json` (latest version); engine/package checks read PyPI JSON for pinned packages.
  - Model hub: Hugging Face (or a mirror you set) for model catalog, downloads, and a "has this repo changed" commit check on reload (`hub_replay.check_for_updates`). Downloads set `HF_HUB_DISABLE_TELEMETRY=1`.
  - Installer (`install.sh` / `studio/install_*_prebuilt.py`): downloads PyTorch, Python packages and prebuilt engines (llama.cpp, stable-diffusion.cpp, whisper, audio, Node.js) from GitHub/PyPI/nodejs.org; the prebuilt pins files hold SHA-256 hashes.
  - Optional, user-configured only: hosted LLM providers (OpenAI, Anthropic, Gemini), MCP connectors, YouTube transcript tool. Not needed for local media generation.
- **Telemetry:** no product analytics SDK found (no PostHog/Sentry/Statsig client; "posthog" appears only as an optional MCP connector name). NVIDIA NeMo Data Designer telemetry is forced off (`NEMO_TELEMETRY_ENABLED=false`) in the data-recipe worker, and that worker installs a public-egress guard.
- **Install hooks:** the installer is a large shell script meant for `curl | sh`; read it first or use the CI-built desktop package.
- **Obfuscation:** none seen in the reviewed paths; base64 appears only for media payloads and the updater public key.
- **Content filters:** no NSFW filter found in the MiniMax-H3 / LTX video paths; mentions of filtering are in hosted-provider and agent code.
- **Verdict:** **clean but phones home** (update checks to GitHub and PyPI, Hugging Face model hub, installer downloads; optional hosted providers only if you configure them). Scoped audit, see above.
