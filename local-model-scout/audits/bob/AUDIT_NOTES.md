# Static Security Audit — `Bndrwe/bob`

- **Repository:** https://github.com/Bndrwe/bob
- **Audited commit:** `1eb7333bbe6519fb262b0d6adef35cf2fdd2a074` (2026-12-28 2:39 AM ET; release `v1.3.3`)
- **Latest release:** [v2.0](https://github.com/Bndrwe/bob/releases/tag/v2.0), published 2027-01-01 2:51 AM ET (America/New_York); see the re-audit below.
- **Previous release:** [`v1.4`](https://github.com/Bndrwe/bob/releases/tag/v1.4), published 2026-12-29 7:39 PM ET (America/New_York); see the re-audit below. Earlier sections refer to `v1.3.3` / `v1.3.2`.
- **Licence:** MIT (the allocator in `heap/` includes Apache-2.0 and MIT code from Rattle and mimalloc)
- **Method:** Read-only static inspection of shallow git clone (`v1.3.3`) on the box; no code, build step, or install script was executed. Cloned source was deleted immediately after inspection. **A static audit is not a guarantee.**

## Re-audit for v2.0 (2027-01-01)

- **Audited commit:** 26cd2390740abda49969008b268e73452331f9e6 (tag v2.0; release published 2027-01-01 2:51 AM ET, America/New_York)
- **Method:** Read-only static inspection of a shallow v2.0 clone and its comparison with v1.4 (181 changed files); nothing was built or executed, and the clone was deleted afterward. **A static audit is not a guarantee.**
- **Installers & supply chain:** tools/install.sh, tools/install.ps1, dependency manifests and release workflows are unchanged. Earlier installer caveats persist: checksum-mismatch fallback to the development branch and unverified helper files downloaded from that branch.
- **MCP & live preview:** The MCP server reduces response size and adds per-script locks so concurrent edits to one saved script happen in turn. It is still a local stdio server and is not a filesystem sandbox. Live preview changes handle script units and tolerate malformed GLB JSON; no new external URLs were found.
- **New code:** Added fluid, cloth, soft-body and related engine code, and an optional image-strip benchmark tool that runs local bob, Valgrind and nm commands. Added lines were scanned for network access, subprocesses, dynamic execution and telemetry; no new external telemetry was found.
- **Prebuilt binary:** dist/bob-linux-x86_64 is 1,299,010 bytes; its SHA-256 (71af3b94…b3aae) matches dist/SHA256SUMS and the digest reported by GitHub for the v2.0 release asset. Among web addresses, its readable strings include only the project URL. The binary and other release assets were not reverse-engineered.

## Verdict (v2.0): clean

## Re-audit for `v1.4` (2026-12-30)

- **Audited commit:** `59e8bde13b324a676246b1bc1ca6f25852b2ec04` (tag `v1.4`, committed 2026-12-29 10:04 AM ET; release published 2026-12-29 7:39 PM ET, America/New_York)
- **Method:** Read-only shallow clone of `v1.4` plus the GitHub `v1.3.3...v1.4` comparison (110 files); nothing was built or executed; the clone was deleted afterward. **A static audit is not a guarantee.**
- **New code:** `src/fall.rt` (physics), `src/jpeg.rt` (JPEG decoder), texture/UV changes in `src/read.rt` and `src/render.rt`: pattern scans found no sockets, HTTP clients or subprocess launches; the only URL in `src/cli.rt` is the existing project link printed by `version`.
- **`tools/glb_bake.py` (new):** runs the local `bob eval` binary with an argument list via `subprocess.run`; no network calls.
- **MCP server (`tools/mcp/bob-mcp.py`, +72/−8):** adds caching of the last eval so only changed parts are reported; new imports are `math` and `decimal` only. Behaviour otherwise as described below (stdio, local subprocesses, local preview server; not a filesystem sandbox).
- **Live preview HTML:** changes add view handling; no external CDN or script loads were added.
- **Installers:** `tools/install.sh` and `tools/install.ps1` are unchanged; README download links were bumped from `v1.3.3` to `v1.4`.
- **Prebuilt binary:** `dist/bob-linux-x86_64` is now 1,232,658 bytes; its SHA-256 (`2a3dd9df…964b2f`) matches `dist/SHA256SUMS`. Binary strings show only the project URL. The binary itself was not reverse-engineered.

## Verdict (`v1.4`): `clean`

## Correction (2026-12-28)

The audit initially published for `v1.3.3` incorrectly stated that `tools/` contained no network calls or subprocesses and that there were no installers or downloaders. This correction restores the detailed `v1.3.2` findings below.

- Both installers, `tools/install.sh` and `tools/install.ps1`, are unchanged between `v1.3.2` and `v1.3.3`. They download binaries and helper files from GitHub, and the checksum-mismatch fallback remains.
- The `v1.3.3` MCP server still launches `bob` subprocesses and connects to its local preview server. The live preview still uses a local HTTP server.
- The new `tools/glb_atlas.py` imports only the Python standard library, Pillow and local GLB helper modules.

## Verdict: `clean`

## Detailed findings from the `v1.3.2` audit

The following detailed findings were recorded for `v1.3.2` (`689603988d84789473f795b675bbe93106859ee0`). Release-specific checksum comparisons below refer to that version.

## Findings
- **Network calls & telemetry:**
  - `src/cli.rt` handles `eval`, `render`, `spec`, `version`, `inspect`, `help` and `convert`. It reads local scripts, meshes and textures, reads `/proc/meminfo` to size rendering work, and writes requested output files. The project URL printed by `version` is text only. Pattern scans across `src/`, `kernel/` and `heap/` found no sockets, HTTP clients, subprocess launches or telemetry. The Rattle sources confine file and console I/O to the CLI; the heap only maps and unmaps memory.
  - `tools/mcp/bob-mcp.py` is a single-file MCP server over stdio, using only the Python 3.8+ standard library. It exposes `spec`, `eval`, `render`, `live_preview` and `inspect`. It runs `bob` (from `BOB` or `PATH`) with argument lists and timeouts, and starts `bob-live.py` when a preview is requested. Its only HTTP requests go to the local preview server it started. Rendered images and reports are returned to the connected MCP client, which may itself send them to a cloud model.
  - The MCP server is not a filesystem sandbox: it checks file extensions but accepts absolute paths and paths outside its working directory, and it can overwrite existing scripts and outputs with the permissions of the account running it. Child processes inherit the environment.
  - `tools/live/bob-live.py` watches a script and the files it references, reruns `bob` into a temporary directory, and serves the model, rendered picture and status through a local HTTP server with server-sent events. It normally binds to `127.0.0.1` without an access key. With `--lan`, it binds to all interfaces (`0.0.0.0`) and requires a random 12-character key (about 59 bits) over plain HTTP; the MCP tool can also enable this with `lan: true`. The server checks Host, Origin and Fetch Metadata headers and sends a restrictive Content-Security-Policy. The only POST endpoint triggers a render. In LAN mode it opens a UDP socket to determine the local network address without sending data. It can launch an installed browser; `--no-open` prevents that.
  - `tools/live/bob-live.html` contains its own JavaScript and styles. No external CDN, font or script loads were found; the only external URL is a clickable link to the project.
  - `tools/blender/bob_import.py` imports local GLB files and, for `.pipe` files, runs `bob eval` with an argument list. It parses script data with `ast` and makes no network calls.
  - Other GLB, CAD, colour and texture utilities work on local files. Optional GPU tools load the installed CUDA, HIP or OptiX driver libraries. Optional manual scripts (`examples/textures/fetch.sh`, `bench/photoreal/fetch_hdr.sh`) download assets from the moving `dev` branch of three.js. The GPU check tool writes a local report that the operator may choose to attach to an issue.
  - No third-party analytics or crash-reporting SDKs (Sentry, PostHog, Mixpanel, Google Analytics) were found.
- **Install hooks & dependencies:**
  - `tools/install.sh` downloads the binary and `SHA256SUMS` over HTTPS from the latest GitHub release, and verifies the SHA-256 before replacing the installed binary. If that fails, including on a checksum mismatch, it falls back to the binary and checksum in the repository's `dist/` directory on the development branch. Setting `BOB_URL` downloads an arbitrary binary without verification; other environment variables can redirect the download sources.
  - It installs into `~/.local/bin` (or `BOB_DIR`) and writes agent instructions to `~/.claude/skills/bob` (or `BOB_SKILL_DIR`). The MCP server, live preview files and agent instructions are downloaded from the development branch, not from the release tag, and are not checksum-verified. It runs `bob version` after installation. It only prints a suggestion for editing shell startup files and a command for registering the MCP server; it uses no `sudo`.
  - On macOS it removes the quarantine attribute from the downloaded binary, and on Apple Silicon it can fall back to downloading and building unverified source from the development branch. Other platforms fall back to Docker with a floating `alpine:3` image; the resulting wrapper mounts the whole home directory and the current directory into the container.
  - `tools/install.ps1` uses the same release and fallback URLs and verifies binaries with `Get-FileHash`, with the same unverified `BOB_URL` override and unverified helper files. It installs under the Windows user's `.local\bin`, adds that directory to the persistent user `PATH`, and writes the same agent skill. If the native Windows build cannot run, it installs the Linux binary inside WSL.
  - No package install hooks were found. MCP and live preview need no third-party Python packages. Optional dependencies are loosely pinned or unpinned: `tools/optix/requirements.txt` (`numpy>=1.24`, `Pillow>=10`), `bench/requirements.txt` (`matplotlib`, `numpy`, `Pillow`), and `cadquery-ocp>=8,<9` for `tools/bob_cad.py`. The Windows cross-build downloads Rust import libraries and checks their SHA-256.
  - The release workflow publishes the Linux binary committed in `dist/`; it does not rebuild that binary in CI. A manually started workflow can rebuild other assets for an existing tag from the branch it runs on, or replace the Linux asset. Workflow actions are referenced by major-version tags.
- **Obfuscation, dynamic execution, & binaries:**
  - The git tree contains one prebuilt executable, `dist/bob-linux-x86_64`, a stripped static x86-64 ELF binary. Its SHA-256 matches both `dist/SHA256SUMS` and the `v1.3.2` release checksum. Other binary files are documentation and benchmark images. No `.exe`, `.dll`, `.so`, `.dylib`, pickle files or git submodules were found.
  - No obfuscated code was found. Base64 is used for embedded glTF data, returning PNG images to the MCP client, and embedding models in standalone preview pages. `src/packed.rt` stores compressed messages and file-format templates generated by `tools/text/pack.py` to reduce binary size. Heap code uses `unsafe` for memory management.
  - `tools/live/bob-live.py` dynamically imports the adjacent `bob-mcp.py`. The optional release-video tool `tools/reel/reel.py` runs shell commands taken from its JSON specification; it is not installed by the installers.
  - Prebuilt release binaries were not statically inspected beyond comparing checksum metadata. Only the committed Linux binary had its file type, checksum and readable strings checked; it was not disassembled or executed. A matching checksum shows that a download matches the published file, not that the binary matches the source.
- **Offline first-run / safe install tips:**
  - Prefer building the pinned commit from source. On Linux, use Bazel 9.3.1 with a separately reviewed checkout of [Rattle](https://github.com/anthropics/rattle) linked at `third_party/rattle`, then run `bazel build //:bob_proved` (or `bazel build //:bob`). Alternatively, `python3 tools/native/build.py linux` translates the sources to Rust and compiles them with rustc; the Rust build is not proved. The Rattle compiler itself was outside this audit.
  - If using a prebuilt binary, download `bob-linux-x86_64` and `SHA256SUMS` from the pinned `v1.3.3` release, run `sha256sum -c --ignore-missing SHA256SUMS`, and copy the MCP and live preview files from the same tag instead of piping the installer into a shell.
  - Once installed, the engine, MCP server and loopback live preview work offline and need no model downloads. Run untrusted scene scripts in a container or sandbox with only the project directory mounted, keep live preview off the LAN, and use `--no-open` to avoid launching a browser.
