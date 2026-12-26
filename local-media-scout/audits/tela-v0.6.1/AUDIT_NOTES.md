# Static Security Audit — sfumato-ai/tela v0.6.1

- **Repository:** https://github.com/sfumato-ai/tela (tag `v0.6.1`, commit `f606750`, released 2026-12-25)
- **Author / Repo age:** Organization `sfumato-ai` (created 2026-11-17, 5 public repos); repo created 2026-11-29 (~3,089 stars).
- **Licence:** Business Source License 1.1 (BSL 1.1, ScrapeGraphAI Inc. d/b/a Sfumato AI).
- **Release binaries:** CI-built via `.github/workflows/release.yml` using GitHub Actions (`softprops/action-gh-release@v2`), with Linux `cu134` and `cu128` tarballs, `libtela_w4a4` shared libraries, and `SHA256SUMS.txt`.
- **Diff review (`v0.6.0..v0.6.1`):** 181 files changed; adds vendored `utf8proc` Unicode tables, multi-threaded `EncodePool` tokenizer, H3 image two-pass reference / upscaling fix (#549), overlong audio fix, and NVIDIA Management Library (NVML) memory accounting / out-of-memory report PID fix. Zero new external network endpoints or tracking/analytics added.
- **Network calls:** Unchanged from prior audited releases — optional runtime downloads from `huggingface.co` and `civitai.com` when passed URL model flags or requesting the TAEH3 preview decoder; `install.sh` downloads release tarballs from GitHub.
- **Install scripts / obfuscation / weights:** No Python `setup.py` or pip hooks; native C++/CUDA binary; loads `.safetensors` / GGUF weights (no pickle).
- **Verdict:** `clean but phones home` (only on optional URL model downloads, TAEH3 preview decoder fetch, or `install.sh` tarball fetch).
- **Note:** Code was statically inspected on an isolated box and never executed. A static audit is not a guarantee. Start offline first (`firejail --net=none` or `unshare -rn`).
