# Audit: tela

Re-audited 2026-12-08 on the box (static review only; no code executed). Previous audit: v0.5.1 (2026-12-07, clean).

- **url**: https://github.com/sfumato-ai/tela
- **version**: v0.5.16 (d0f2a50, release 2026-12-08 12:28 UTC). Releases since v0.5.1: v0.5.2, .3, .4, .6, .8, .16 (plus untagged-in-notes builds in between).
- **verdict**: clean
- **licence**: CHANGED in v0.5.2 (PR (pull request) #114) from "Sfumato Source-Available Community License 1.0" to **Business Source License 1.1** (Licensor: ScrapeGraphAI Inc. d/b/a Sfumato AI). Additional Use Grant still allows free production use for individuals (personal/non-commercial) and entities under USD 1M total finances; Change Date 4 years after each version's release -> Apache-2.0. A CLA (contributor licence agreement) gate was added for contributors.
- **age/authors**: repo first commit 2026-11-29; main author Francesco Saverio Zuppichini; new outside contributors this week (fangd123, aelde, PigHoush, Kiteretsu77 = CodecOPSD author).
- **ci** (automated build): yes. All releases published by github-actions[bot] from .github/workflows/release.yml with SHA256SUMS.txt. Builds now come as cu134 (driver R580+/CUDA 13.0+) and cu128 (R570+). New release assets libtela_w4a4-linux-x86_64-{cu128,cu134}.so (prebuilt W4A4 (4-bit weights, 4-bit activations) library for a "coming soon" ComfyUI-Tela loader).
- **diff v0.5.1..v0.5.16**: 273 files, +58.7k/-10.7k. Biggest piece is a vendored cpp-httplib (native/third_party/cpp-httplib/httplib.h, MIT); its Client class is used only in native/tests. serve.h default host is 127.0.0.1; **caveat**: `--listen :PORT` with an empty host binds 0.0.0.0 (serve.cpp:55), so always pass `--listen 127.0.0.1:PORT`. comfyui/tela_nodes.py talks only to the user-set server_url (default http://127.0.0.1:8765). install.sh downloads the release archive from github.com/sfumato-ai/tela/releases only. CI (automated build) workflow downloads CUDA from developer.download.nvidia.com (build time only). No telemetry/analytics, no new hardcoded external hosts in runtime code, no eval/exec/base64, no binaries committed, no long obfuscated lines. Python subprocess use is in dev scripts (cuobjdump, git rev-parse, VRAM test harness).
- **new features**: 9 samplers incl. ComfyUI-compatible res_multistep, er_sde, euler_ancestral, dpmpp_2m/2m_sde/3m_sde (v0.5.3); "big speed ups" (v0.5.2); FastH3 Omni 32-bin audio head (v0.5.4); NVIDIA AnyFlow 2.0 4-step distiller (v0.5.6); CodecOPSD :ref LoRA (low-rank adaptation) required for --ref-tokens codec (v0.5.2); adjustable terminal preview (v0.5.16). Still no video extend or latent-upscale pass found in README/docs.

Raw grep output: .scan_raw_0516.txt (from ../scan.sh)

## Update 2026-12-09: v0.5.16 -> v0.5.18
- Releases v0.5.17 (2026-12-08 15:49 UTC) and v0.5.18 (2026-12-09 00:35 UTC), both by github-actions[bot] with SHA256SUMS.txt.
- 39 commits, 166 files. Mostly refactors (core/os and serve split into folders), test/CI (automated build) hardening, 9 regression fixes, deterministic W4A8 (4-bit weights, 8-bit activations) SwiGLU LoRA fix.
- Diff grep: no new network client code, no new hosts in runtime code. popen_cmd only moved from os.cpp to os/proc.cpp (same callers: doctor + check). curl lines are CI toolchain installs only.
- serve still defaults to 0.0.0.0 when --listen has no host: keep passing --listen 127.0.0.1:PORT.
- Licence still BSL-1.1; main branch (after v0.5.18) adds an ENTERPRISE.md and a licence line in the startup banner.
Verdict: clean.
