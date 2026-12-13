# magnitudedev/magnitude HEAD 61035d0 (2026-12-12 9:40 PM ET) static audit

Static audit only: code was read on the box, never run. A static audit is not a guarantee.

**Verdict: clean but phones home**

## What it is
Apache-2.0 open-source inference engine plus a coding-agent CLI, desktop app and web UI (about 18.9k stars, created 2026-06-12). Rust engine with its own CUDA/Metal/Vulkan/CPU kernels ("seismic"); TypeScript for the agent, daemon and installers. Streams MoE experts from VRAM, RAM and SSD. Loads GGUF models from Hugging Face. Shallow clone is about 155 MB: roughly 1,580 .rs, 1,825 .ts, 270 .py and 170 .cu files, so this is a large codebase; the pass was targeted greps plus reads of network, install, update and telemetry paths, not a line-by-line review.

## Checks
- **Prebuilt binaries in the repo:** none that run. Only test fixtures (.bin quantisation vectors, a .gguf.gz test file) and demo GIFs/MP4s. Release binaries come from signed GitHub releases and were not inspected; build from source or use the Docker image if you try it.
- **Install hooks:** package.json "prepare" scripts are local build steps (version generation, a ripgrep prepare step). 20 Rust build.rs files exist; only one (inference/service/server/build.rs) runs a command, and it only invokes rustc. No build.rs fetches anything.
- **Installer:** the documented install is `curl -fsSL .../install.sh | sh`. The script (packages/release/resources/install.sh) is long and checks a SHA-256 plus a publisher signature (openssl on Linux, Apple code signature on macOS) against metadata from a release origin, and downloads only from github.com/magnitudedev releases. Prefer reading it and pinning a version (--version) over piping blindly.
- **Telemetry:** OpenTelemetry (OTLP over HTTP) is built in; its default endpoint is a local collector on loopback and export failures are ignored. No third-party analytics SDKs (no posthog, sentry, mixpanel) found.
- **Phones home:** (1) an update checker (hosted update source plus GitHub releases API) runs on a schedule in the desktop/daemon app; (2) an optional "Magnitude Pro"/cloud provider points at the vendor's hosted API; (3) model downloads go to huggingface.co. The README says prompts and files stay on the machine; I found no code uploading prompts to a vendor endpoint, but the cloud provider path is there by design.
- **Server bind:** the inference service defaults to loopback. A "network access" setting exists to expose it to the LAN with an API key; leave it off.
- **Obfuscation:** none found (no eval of strings, no encoded blobs). Agent code legitimately spawns child processes (shell tools, ripgrep); that is the product, but treat the agent features as running commands for you.

## Caveats
- Large, fast-moving, very new project; pin a tagged release.
- Docs state that on a machine with several GPUs a model runs on one GPU only.
- Speed numbers quoted by the project (e.g. its benchmark chart) and in social posts were not reproduced.
