# Static audit: perfectgf/lora-dataset-studio (LoRA Dataset Studio, LDS)

Audit date: 2026-12-27 (ET). Static review only. No code from the repo was executed, installed or imported.
Nothing was published or pushed.

## 1. Source and version

- Repo: https://github.com/perfectgf/lora-dataset-studio
- Default branch: `v2` (origin/HEAD -> origin/v2). Other branch: `v1`, last commit 2026-09-15 (legacy line).
- Audited commit (v2 HEAD): `ca81bdac7ad184e849848e759f65f759b907f95d` (2026-12-27 06:42 ET, "fix(readme): restore Patreon, Discord and Vast.ai links at the top").
- Latest release tag: `v2026.11.16.10`, commit `0504fc68ab5a5d72a281c559ef011259d684b22f`, published 2026-12-26 14:12 ET.
  HEAD is exactly one commit past that tag, and that commit only changes README.md.
- 93 tags. Releases are frequent (several per week in December).
- Public plugin catalog repo: https://github.com/perfectgf/lora-dataset-studio-public-plugins (main, commit `6df74dbe371037c8d7f5a45e308151cb30994999`, 2026-12-27 01:00 ET). Cloned next to this folder for inspection only.

## 2. GitHub metadata

- Repo created 2026-07-05 09:43 ET. First commit 2026-07-04. About 3,579 commits on v2.
- Stars 524, forks 64, open issues 3.
- Owner account `perfectgf`: created 2025-10-10, 6 public repos (this repo, the public plugin catalog, a GitHub Pages site, one ComfyUI node repo ComfyUI-Krea2-Enhancer, and two forks of awesome lists), 11 followers.
  History is concentrated on this project since July 2026. Most commits use a project noreply identity; a few come from other contributors.
- CI: workflows CI, Docs site, release. 1,324 Actions runs; recent runs succeed.
- Release asset: `LoRA-Dataset-Studio-windows.zip` (5.6 MB), uploaded by github-actions[bot] from `.github/workflows/release.yml` (windows-latest, tag push, runs tests, builds ZIP).
  Asset digest reported by GitHub: sha256:83bf11bab25271d2dd19c9bbedf75a2423f510925a58a8cdc018dce4f4fc103e. Downloaded copy matches.
- The ZIP holds 597 files, no .exe/.dll/.pyd/.so. Its files are byte-identical to the tagged source tree; it adds only build_info.json (version, tag, commit 0504fc68, build time).
  It omits docs, tests, Docker files, and the `bundled/` plugin sources. Plugins come from the signed store.
- Conclusion: release binaries are not involved; the release is a CI-built source bundle. Provenance looks consistent.

## 3. Licence and monetization

- LICENSE: PolyForm Noncommercial License 1.0.0. Noncommercial and personal/hobby use permitted. Commercial use needs separate permission from the licensor.
- Same licence in bundled plugin LICENSE files (api_engines, civitai_publish, cloud_training, dlss5, image_upscale, moback, panorama_360, qwen_dataset, remove_background, resource_monitor, seedvr2, video) and sdk/frontend/LICENSE.
- Third-party: backend/comfy_nodes/lds_h3_attention and bundled/video/.../lds_h3_fast_writer are Apache-2.0 (derived from jacokon/fasth3-live); backend/comfy_nodes/lds_moss_image/vendor is Apache-2.0 (OpenMOSS). Fonts are OFL. Vendored antlr wheel is BSD.
- Model terms noted by the project: MiniMax H3 licence grants no rights in four territories (the app shows a one-time acknowledgement before video training); Iris-360 and RMBG 3.0 are noncommercial.
- Monetization: Patreon membership ("LDS Member", plus "New Releases" and "Full Catalogue" tiers) gets updates early, reserved features, and member plugins. GitHub Sponsors also listed. vast.ai links are affiliate links (README says 3% of referred spend).
- Public vs member plugins:
  - 16 public plugins, all with source under `bundled/`: api_engines, camera_angles, canvas, civitai_publish, cloud_training, hf_publish, image_upscale, moback, model_tools, panorama_360, qwen_dataset, remove_background, resource_monitor, scrape, seedvr2, video.
    dlss5 is also under bundled/ but is Windows-only and not in the 16-plugin public catalog.
  - 29 member plugins named only in the README (Creative Library, Multi-subject, Angle Variations, Prompt Writer, Studio Light, Face Swap, Image Adjust, Remove Background Studio, PiD 4K Upscale, Steppe Upscale, Qwen Watermark Cleaner, Dataset Pilot, Video Frames, Art Sources, Telegram Archive, LoRA Manager, Full Model Files, Cloud Session, Agent Connection, Film Director, First-person POV, Video Studio, H3 Video Decoders, Video Crop, Video Upscale, Regenerate 2K, Video Workflow, Civitai Studio, RedGIFs). Their source is not in the public repo.
- How gating works in code:
  - Public catalog: TUF-signed metadata on raw.githubusercontent.com/perfectgf/lora-dataset-studio-public-plugins, root pinned in store/public-root.json (Ed25519, root threshold 2).
  - Member catalog: store/patreon.json points at https://lds.perfectgf.fr, with its own pinned TUF root. Member products use ids like `local.creative_library` or the `patreon.` namespace.
  - backend/app/plugins/membership.py marks those ids as members-only. Runtime access asks the service `GET /v1/library`; results cached at most 15 s. If the service is unreachable, access is not extended. Disconnecting locks member plugin routes.
  - Member core updates are signed git bundles/ZIPs from the same service, checked against TUF length and SHA-256.
  - The public core and public plugins need no account.
  - `bundled/` sources are loaded only in development mode (`LDS_PLUGIN_DISTRIBUTION=development`); normal installs get plugins from the store.

## 4. Static security review

### Network endpoints

| Host | When | Purpose |
|---|---|---|
| github.com / api.github.com | On load and hourly; no off switch (docs say so) | Update check: git fetch on a checkout, releases API on packaged installs |
| raw.githubusercontent.com/perfectgf/lora-dataset-studio-public-plugins | Opening Plugins / Setup plugin step, installs, updates | Public plugin catalog (TUF) and plugin archives |
| lds.perfectgf.fr | Plugins page (member catalog metadata), member linking, member downloads; Setup installs of models, node packs, Python/Ollama runtimes, pip packages | Author-run service: member catalog and verification (`/v1/library`, `/v1/patreon/*`, `/v1/grants`), and a mirror of models, node-pack ZIPs, Python builds, Ollama builds, and a pip index under /models/tools |
| www.patreon.com | Only when connecting a membership | OAuth-style link; app never sees Patreon credentials |
| eu.i.posthog.com | Only if optional usage statistics are enabled (off by default; missing/corrupt consent stays off) | Opt-in usage stats: random install id, coarse feature/outcome data, version, OS |
| huggingface.co (+ hf CDN) | User-started model downloads | Weights |
| civitai.com / civitai.red, b2.civitai.com | Scraper, prompt browser, publishing, model links | Only when used |
| generativelanguage.googleapis.com, api.openai.com, auth.openai.com, chatgpt.com, openrouter.ai | Only with configured API engines | Cloud image generation |
| console.vast.ai | Only with cloud training / LDS Cloud | GPU rental |
| reddit, pexels, duckduckgo, instagram and gallery sites | Only when scraping | Web scraping plugin |
| pypi.org, download.pytorch.org | Some plugin/node dependency installs | Packages (Setup installs otherwise use the author's mirror with locally shipped checksums) |
| 127.0.0.1 ComfyUI, Ollama, LM Studio | Local | Local services |

- Supply-chain note: many Setup downloads come from lds.perfectgf.fr rather than upstream. Node-pack ZIPs are pinned by SHA-256 in paths/manifests; pip checksums are shipped in backend/app/services/tool_packages.txt and written into a local index, so the server does not vouch for its own files. Still, trust rests on the author.
- LDS Cloud copies configured service API keys (Civitai, Hugging Face, OpenAI, Gemini, OpenRouter, Reddit, Pexels) to the rented machine. Optional feature; avoid it.
- Instagram scraping can fall back to browser_cookie3 to read Instagram cookies from Firefox/Chrome profiles. Optional scrape extra; do not install it if unwanted.

### Install-time hooks

- No setup.py, no pyproject build hooks, no npm pre/postinstall scripts.
- start.sh (Linux/macOS): picks Python 3.11-3.12, creates ./.venv, runs `pip install -r backend/requirements.txt`, starts backend/supervise.py. No sudo, nothing system-wide, no Python download.
- start.bat (Windows): may download a standalone CPython 3.12 via scripts/bootstrap_python.ps1 from astral-sh/python-build-standalone, checking the GitHub asset digest.
- Pinokio install.js/start.js: uv pip install of backend requirements.
- ComfyUI: connects to an existing install. LDS copies its own node packs from backend/comfy_nodes into ComfyUI custom_nodes when the user clicks Setup; at boot it refreshes only copies already installed, and leaves absent ones absent. Third-party node packs are fetched on click, SHA-256 pinned.

### Code safety

- `eval(` hits are all `model.eval()` (PyTorch inference mode). No builtin eval of strings.
- `exec(` hits are JS regex `.exec(` plus three test files that exec probe snippets. None in runtime app code.
- No os.system. `shell=True` appears only in a comment saying never to use it.
- subprocess is used widely (pip, git, ffmpeg, trainers) with argument lists.
- base64.b64decode is used for image payloads from API engines, plugin transaction data and HF file content. No encoded payload execution found.
- No long base64 blobs found outside lockfiles/checksum lists.
- No .exe/.dll/.so/.pyd in the repo. Only binary-ish files: fonts, screenshots, one wheel.
- Vendored wheel bundled/seedvr2/resources/wheels/antlr4_python3_runtime-4.9.3+lds.1: extracted and diffed against the PyPI 4.9.3 sdist (sha256 f224469b... matches provenance.json). The antlr4 runtime is identical.
- Plugin loading: plugins are imported in-process (importlib) and are trusted code once installed. Store installs verify TUF signatures plus manifest and archive SHA-256. A user can also upload a plugin ZIP through /install after a consent screen; that path checks archive structure, not a signature. Do not sideload plugin ZIPs.
- backend/extensions/ is a gitignored drop-in folder loaded at boot if present. Not shipped. Do not place anything there.
- The plugin SDK packaging tool rejects dynamic code patterns, but that is a packaging profile, not a sandbox.

### Dependencies

- backend/requirements.txt: mostly pinned (Flask 3.1.3, SQLAlchemy 2.0.52, requests 2.34.2, Pillow 13.0.0, tuf 7.0.1, ...). Some lower bounds: certifi, psutil, huggingface-hub, PyYAML, Send2Trash, numpy.
- Optional extras (requirements-ml.txt, scrape requirements) use bounded ranges; yt-dlp has a floor and no cap by design.
- No git+ URLs in runtime requirements. No typosquat-looking names seen.
- Frontend is shipped prebuilt; npm deps are ordinary (react, vite, tailwind, lucide-react, ...).

### Weights and serialization

- No model weights committed.
- torch.load calls use weights_only=True. No weights_only=False. No pickle.load.
- np.load uses allow_pickle=False.
- Face models are InsightFace antelopev2 ONNX files.
- Civitai link handling prefers safetensors and rejects pickle-only files.

## 5. Hardware and workflow fit (16 GB cards, 64 GB RAM, Linux, no sudo)

- Linux: supported through start.sh since late November 2026 (issue #78). Needs Python 3.11 or 3.12 with the venv module already present; without sudo, a missing venv module cannot be installed with apt. The release ZIP is Windows-oriented (start.bat, no bundled plugin sources), so a git checkout of v2 is the Linux route.
- The requirements doc says Windows is the tested full local stack; on Linux, local generation and training go through the ComfyUI and ai-toolkit connected in Settings and are "not part of the tested setup". Expect some rough edges.
- ComfyUI: uses an existing local ComfyUI over its local API and reads extra_model_paths.yaml. It can copy its own node packs into that ComfyUI's custom_nodes on request. Docker GPU mode can create a separate ComfyUI, not needed here.
- Uncensored: local engines (Klein, Krea 2 Edit) allow NSFW; `nsfw=True` drops the SFW clamp for local Klein only. The route refuses NSFW shots on API engines (Gemini, ChatGPT, OpenRouter), which are moderated by the providers. Captioning defaults to an abliterated vision model and offers an Explicit vocabulary. No local safety checker found. Code default engine is local Klein.
- VRAM/RAM:
  - Local image generation about 16 GB VRAM (Klein 9B fp8). Fits one 16 GB card.
  - Training: Z-Image/SDXL 16 GB; Krea 2 wants 24 GB at 1024 px, 768 px below 24 GB; FLUX.2 Klein 4B 16-24 GB; FLUX.1 about 24 GB.
  - RAM recommendation 16 GB+; 64 GB is fine.
  - MiniMax H3 video: supported in the public Video lane plugin. Default weights are minimax_h3_fl2va_pruned_int8_convrot plus qwen3vl_32b_minimax_h3_nvfp4_awq text encoder, fp16 video VAE, fp32 audio VAE. Optional INT8 video VAE, SageAttention, Spectrum. About 39.5-43 GB of H3 weights on disk. Runs on ComfyUI, so 16 GB relies on ComfyUI offload; not measured here.
  - NVFP4: used for the H3 text encoder. Blackwell sm_120 suits it; Ada sm_89 has no native FP4.
- Alt Angle: no match for "alt angle", "alt-angle" or "altangle" in the v2 or v1 branches, commit messages, or the public plugin catalog. Angle features that exist publicly: the Camera angles plugin (still images, Qwen-Image-Edit + Multiple-Angles LoRA) and Video Bank camera-motion labelling (labels existing clips). "Angle Variations" is a member plugin with no public source. This matches the earlier finding that the Alt Angle LDS plugin is not released.
- Licence caution for commercial use: PolyForm Noncommercial. MiniMax H3 territory terms apply to H3 use.

## 6. Verdict

**clean but phones home**

Contacts, without being asked:
- github.com / api.github.com: update check on load and hourly, cannot be disabled in settings.
- lds.perfectgf.fr: member catalog metadata is read when the Plugins page loads its catalog (no membership needed for that read).

Contacts when the user opens or uses features:
- raw.githubusercontent.com (public plugin catalog) when browsing or installing plugins.
- lds.perfectgf.fr for Setup downloads of models, node packs, runtimes and pip packages.
- huggingface.co, civitai, scraping sites, cloud APIs, vast.ai only when those features are used.
- eu.i.posthog.com only after opt-in.

No malicious code, obfuscation, install hooks, or unsafe deserialization found. Plugins run in-process, and manual ZIP sideloading skips signature checks.

## 7. Offline first run

- Prepare the venv while online first, because start.sh runs pip on every launch. Then:
  `firejail --net=none ./start.sh`
  firejail --net=none keeps loopback, so the browser UI and local ComfyUI/Ollama on loopback still work.
- Or: `unshare -rn sh -c 'ip link set lo up && ./start.sh'` (unshare -rn starts with loopback down; bringing it up needs no sudo inside the user namespace).
- If pip tries to reach an index offline, add `PIP_NO_INDEX=1`.
- Offline, the update check, plugin store and downloads fail harmlessly; already installed plugins and local models keep working.

A static audit is not a guarantee. It cannot see server-side content served later by the plugin store, the author's download mirror, or future updates.
