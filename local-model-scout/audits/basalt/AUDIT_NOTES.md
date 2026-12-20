# jesdga95/basalt v0.8.0 (bb70ebe, 2026-12-15 12:17 PM ET) static re-audit

Static audit only: code was read on the box, never run. A static audit is not a guarantee.

**Verdict: clean but phones home** (only the optional API-docs pages; see below)

## Scope read
Blobless clone with hooks disabled; full diff from the previously audited commit 10a5f1b to tag v0.8.0 (569 files, +30,790/-5,386 lines). Targeted greps over every added line for network, process, download, deserialization and obfuscation patterns, plus reads of the new release workflow, the doctor build file and the files those greps flagged. Clone deleted afterward.

## Checks
- **Dependencies / install hooks:** `pyproject.toml` and `uv.lock` unchanged. No setup.py, install.py or build.rs added. No FetchContent/ExternalProject/file(DOWNLOAD) added; no curl|sh or wget|sh.
- **Prebuilt binaries / pickle in the repo:** none added. The new `release.yml` builds release archives in CI (CUDA 13.0.2, actions pinned by SHA, read-only token); those archives are prebuilt binaries and were not inspected. Build from source.
- **Network at run time:** new Python urllib code only requests the server's own `/health` on loopback (wildcard binds are mapped to 127.0.0.1/::1 for the probe). New `sys/socket.h` use is an AF_UNIX socket for local shared memory. **Outbound:** `serve/api/openapi.py` serves `/docs` and `/redoc` pages that load Swagger UI (`swagger-ui-dist@5`) and ReDoc (`redoc@2`) from unpkg.com, unpinned major versions, when a browser opens them. Nothing else outbound was found.
- **Telemetry/analytics:** none. "Telemetry" in the diff is local GPU/throughput stats and the `/metrics` endpoint. CI posts a Discord release announcement from GitHub Actions only, never from a user's machine.
- **Obfuscation:** no eval/exec of strings, no base64-decoded payloads; base64 mentions are API field descriptions.
- **Subprocess:** no new os.system or shell=True found in added lines.

## Caveats
- About 30k new lines were grep-reviewed, not read line by line.
- `basalt doctor` checks the local driver, cuBLAS and packages and only links to the uv install page; it was not seen to download anything.
- Avoid the `v0.8.0-test.*` pre-release tags.

---
# jesdga95/basalt v0.7.3 / HEAD 10a5f1b (2026-12-13 6:58 AM ET) static audit

Static audit only: code was read on the box, never run. A static audit is not a guarantee.

**Verdict: clean**

## What it is
C++/CUDA local inference engine (MIT, about 6.6k stars, created 2026-10-06, v0.7.1 to v0.7.3 shipped within 5 days) with a Python OpenAI/Anthropic-compatible server and a web UI. Serves Qwen4-35B-A3B, Qwen3.8-Flash-Next, DeepSeek-V4.1-Flash, Inkling 2 Mini, Gemma 4 and others from its own `.basalt` pack format. Blackwell-only (sm_120/121); a single Ada or Ampere card can join only as a "peer" for Flash-Next, GLM-5.3-Flash, DeepSeek and Hy4-flash, and only when built with `-DPEER_ADA=ON`. Qwen4-35B-A3B runs on a single Blackwell card.

## Scope read
Shallow clone (depth 1, hooks disabled, no submodules, no LFS). About 2,875 files: 860 .cpp, 546 .hpp, 194 .cu, 168 .cuh, 383 .py, 20 .js, 437 .json. Full line-by-line review of about 1,800 C++/CUDA files was not done; the pass was targeted greps plus reads of every network, process, download and install path.

## Checks
- **Prebuilt binaries in the repo:** none (no .so/.dll/.exe/.a/.o/.whl/.zip/.onnx). Largest file is a 2.6 MB demo GIF. Note: GitHub *release archives* are prebuilt binaries and were not inspected; build from source instead.
- **Pickle:** no .pt/.pkl/.pth/.bin. Weights are its own `.basalt` packs and GGUF/safetensors.
- **Install hooks:** no setup.py, install.py or build.rs. `pyproject.toml` is "package = false" with 9 exact-pinned runtime deps (numpy, jinja2, markupsafe, regex, pyyaml, tqdm, pillow, pypdf, psutil) and a `uv.lock` with 382 sha256 hashes, all from pypi.org. Build runs `uv sync --locked`.
- **Downloads at build time:** only `cmake/python_env.cmake` fetches uv from github.com/astral-sh/uv releases when uv is not on PATH, with an `EXPECTED_HASH SHA256` check. No FetchContent/ExternalProject, no curl|sh, no wget|sh.
- **Network at run time:** the docs imply a loopback default (its Docker instructions need an explicit wide bind; I did not find the default in code, so always pass an explicit loopback host) and the web page stays on loopback unless told otherwise; it has a request-path SSRF guard for image/video URLs (blocks private, link-local and metadata ranges, reads capped at 32 MB image / 1 GB video, off for remote clients unless the operator allows hosts). No libcurl, sockets or HTTP client in the C++ engine. Python network code is limited to that image fetch and tests.
- **Converter tools:** `tools/convert/mtp_fetch.py` reads tensor ranges from huggingface.co (honours an HF_ENDPOINT override) and checks every tensor against pinned SHA256. User-initiated only.
- **Telemetry/analytics:** none. `serve/util/telemetry.py` is local GPU stats via NVML (dlopen of libnvidia-ml). The web UI fetch() calls all go to the local server's own API. No sentry/posthog/analytics endpoints.
- **Obfuscation:** no eval/exec of strings, no marshal/pickle loads, no encoded blobs. base64 use is legitimate (tiktoken vocab parsing, data: URLs, document upload). The one `exec` in chat.js is the web UI's own tool-call dispatcher.
- **Subprocess:** the Python server launches its own engine binary with Popen and a lifeline helper so it cannot outlive the server. No os.system and no shell=True anywhere in serve/ or tools/.
- **CI:** 10 GitHub workflows including community benchmark PR gating; none run on a user's machine.

## Caveats
- The project is about 10 weeks old with a very fast release cadence; pin a tag and rebuild from source rather than tracking main.
- Community packs on Hugging Face (`.basalt` files, STQ packs by third parties) are a separate trust decision; this audit covers the engine repo only.
- Quality/speed numbers quoted in the README were not reproduced.
