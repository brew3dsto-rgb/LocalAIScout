# Static Security Audit: sfumato-ai/tela main (PRs #499 & #500, commit 1e3c35d)

- **Repo:** https://github.com/sfumato-ai/tela
- **Reviewed range:** `v0.5.26...1e3c35d` (4 commits, 2026-12-20 to 2026-12-21)
- **PRs:** #498 (`fccaaa5`), #499 (`312ce9e`), #500 (`1e3c35d`)
- **Licence:** Business Source License 1.1 (BSL 1.1)
- **Release binaries:** Not yet tagged as a release; changes are on `main` post-v0.5.26. Prior tagged releases are Continuous Integration (CI)-built with `SHA256SUMS.txt`.
- **Static grep findings:**
  - Network calls in diff: None in runtime C++/CUDA source. The only `curl` lines in the diff are in `.github/workflows/ci.yml` and `release.yml` (CUDA keyring and `ccache` setup on CI runners).
  - Obfuscation / eval / exec / pickle: None. A `base64` string in `native/tests/cpu/h3_av_latent.cpp` is a unit-test fixture for safetensors data-URI rejection, and `os::run_subprocess_stdin` is used only in a CPU unit test invoking `tela decode`.
  - Weights format: Canonical `tela_av_latent_v1` uses `.safetensors` (header-only prober, atomic writer). No pickle (`.pt`/`.ckpt`/`.bin`).
- **Inherited behaviour:** `tela` as a whole retains its prior **clean but phones home** verdict because `tela pull` (opt-in) and missing Tiny AutoEncoder for H3 (TAEH3) preview weights contact `huggingface.co`.
- **Verdict:** **clean but phones home** (diff itself adds zero network calls).
- **Note:** A static audit is not a guarantee. Build from source or wait for the next CI-signed release, and run offline with `TELA_OFFLINE=1 unshare -rn` or `firejail --net=none`.
