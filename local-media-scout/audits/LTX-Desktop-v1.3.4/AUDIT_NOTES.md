# Static Security Audit: Lightricks/LTX-Desktop v1.3.4

- **Repo:** https://github.com/Lightricks/LTX-Desktop
- **Reviewed tag:** `v1.3.4` (2026-12-21)
- **Repo age & author:** Created 2026-03-04 (2,556 stars); official Lightricks organization.
- **Licence:** Apache-2.0
- **Release binaries:** CI-built Linux `LTX-Desktop-x86_64.AppImage` and `LTX-Desktop-amd64.deb` alongside macOS/Windows builds and embedded Python dependency hash manifests.
- **Static grep findings:**
  - Telemetry / analytics: `electron/analytics.ts` sends usage events to `https://ltx-desktop.lightricks.com/v2/ingest` (controlled by `analyticsEnabled` in app settings).
  - Auto-downloads / external endpoints: `electron/python-setup.ts` fetches embedded Python archives from `https://github.com/Lightricks/ltx-desktop/releases` with fallback to `https://storage.googleapis.com/ltx-desktop-artifacts`; `backend/handlers/hf_auth_handler.py` and `electron/ipc/app-handlers.ts` contact `https://huggingface.co` (model downloads, licence fetch, optional OAuth); Content Security Policy (CSP) allows media previews from `https://videos.ltx.io` and `https://storage.googleapis.com`, and optional external links open `console.ltx.video` / `fal.ai`.
  - Obfuscation / malicious hooks: None found.
- **Verdict:** **clean but phones home** — Sends usage analytics to `ltx-desktop.lightricks.com/v2/ingest` unless disabled, downloads embedded Python/models from GitHub/Google Cloud Storage/Hugging Face, and includes optional hosted-API links.
- **Note:** A static audit is not a guarantee. Disable analytics in settings, and once local LTX-2.3 weights and the Multiple Subject Reference IC-LoRA are cached, launch offline with `firejail --net=none` or `unshare -rn`.
