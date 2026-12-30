# Audit: AtomicBot-ai/ComfyUI-MAGI2-Atomic + AtomicChat/MAGI-2-W3A8 (2026-12-29)

Static inspection only. Nothing from the repo, the release archive or the weights was executed, imported, built or installed. The large weights were not downloaded; only byte ranges (headers, zip directory, pickle stream) were read. A static audit is not a guarantee.

## Verdict: clean

No network calls, telemetry, install hooks or hidden downloads in the node code or the shipped binaries. Acceptable for an isolated, offline test, with the conditions listed under "Safety recommendations".

## Identity and provenance

- Repo: https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic (not marked as a GitHub fork; a source snapshot of alisson-anjos/MAGI-2-ComfyUI at 7ffebb578eb8de1669a228dcb903f0e00fa1f81a, per CHANGES.md).
- HEAD audited: 60fdb0195c8472b31000d41ad75df84dba3e19aa (2026-12-29 4:57 PM ET). 10 commits, all on 2026-12-29 between 3:12 PM and 4:57 PM ET.
- Release v0.1.0 tag: 83df2c49c59535a40cb6d8aa186e821ebe3ddae6 (the first commit). Between the tag and HEAD only README text and benchmark/documentation files changed; no code, build script or native source changed.
- Repo created 2026-12-29 3:11 PM ET. Organisation AtomicBot-ai created 2026-02-05, 30 public repos (local inference apps and engines, several forks of llama.cpp and similar), 563 followers. All commits are by one account created 2020-05-18 with 16 public repos.
- Weights: https://huggingface.co/AtomicChat/MAGI-2-W3A8, current revision 9ccfc8b984aee062a1e533942e2da83830d8f6a9 (2026-12-29 5:01 PM ET). The model card pins revision 2476fcfcbb61c291b21a4711d5c9f92535259917; the weight files, index, config and SHA256SUMS are identical at both revisions (same LFS object ids). HF org AtomicChat: verified, 199 models, 4.8k followers, active since at least May 2026. Repo created 2026-12-29 9:44 AM ET. Public, not gated.
- Licence: MAGI Model Community License Agreement v1.0, byte-identical in the GitHub repo, the HF repo and upstream MAGI-2-ComfyUI (sha256 c00b2ca0614dfd10165748d87413e9c9fabf2675a17f5ffdb4651f6beb459616). Non-commercial only; for-profit use, including internal evaluation, needs written authorisation from Sand AI. Annex 1 bans generating or spreading pornographic content. The grant is worldwide; no territory exclusion. So this model is not "uncensored" in licence terms, even if outputs are not filtered.

## Release archive

- File: ComfyUI-MAGI2-Atomic-Q3-16step-Linux-RTX5090-cu128.zip, 1,090,710 bytes, uploaded 2026-12-29 4:12 PM ET by a user account, not by CI.
- SHA256 a061d49e9a1a882110caf1eab80d68f2ff53b268984b122450383745cb4cba58. Matches the release SHA256SUMS and the GitHub asset digest.
- No .github directory in the repo, so there is no CI build. The binaries were built by hand.
- 93 entries, no symlinks, no path traversal. Three ELF binaries: build/magi-denoise, build/magi-head, build/libatomic_magi.so.
- Source comparison: every non-binary file in the archive has the same git blob hash as the v0.1.0 tag commit 83df2c4. Nothing extra, nothing missing, nothing modified. The 19 engine checksums in benchmarks/rtx-5070-q3/engine-sha256.txt (3 binaries + 16 source files) all match the archive.
- Binary SHA256:
  - build/magi-denoise 333cea5fa8c97faf16f5260864c62b672145bad7bbe67954a331707d94f05ec4
  - build/magi-head d7706fa3b4a454ce0e0bad15caa201c1f22d6c02244b4a1353339cd1b8ac0a9f
  - build/libatomic_magi.so 24d3729766c1e5beb7cd6db4da1fb5d76c1e7d2dce757d7a80725fbea93f82db
- Binary inspection (file, readelf, strings; ldd not used):
  - All three are x86-64 ELF, built with GCC 13.3 on Ubuntu 24.04 and CUDA 12.8 (V12.8.93). Not stripped.
  - Needed libraries: libcudart.so.12, libcublas.so.12 (libatomic_magi.so); magi-denoise also needs libtorch, libtorch_cpu, libtorch_cuda, libc10, libc10_cuda and libcrypto.so.3 (OpenSSL 3). runner.py puts the node build dir, torch/lib and the venv nvidia/*/lib dirs on LD_LIBRARY_PATH, so CUDA and Torch libraries come from the ComfyUI environment.
  - Highest symbol versions: GLIBC_2.38 and GLIBCXX_3.4.32 (magi-denoise, magi-head). The host glibc must be 2.38 or newer and libstdc++ must provide GLIBCXX_3.4.32 (GCC 13 libstdc++). Ubuntu 24.04 / Linux Mint 22 meet this; Mint 21 (glibc 2.35) would not.
  - CUDA fatbin (parsed from .nv_fatbin): libatomic_magi.so and magi-head each contain one sm_120 cubin and one compute_120 PTX entry. No sm_89 or sm_86 code. The prebuilt runs only on Blackwell SM 120 cards (RTX 5070 Ti yes; RTX 4070 Ti SUPER no). magi-denoise itself has no fatbin; it uses libatomic_magi.so.
  - Undefined dynamic symbols: no socket, connect, bind, getaddrinfo, curl, SSL/TLS, system, popen, exec or dlopen. The only OpenSSL import is SHA256, used for noise seeding and fingerprints (native/storage.hpp, native/denoise.cpp).
  - Strings: no URLs, no IP addresses. Build paths under a container-style /root/ab/... directory; magi-denoise reads /proc/self/io for disk-read counters. magi-head RUNPATH includes its build directory; harmless, $ORIGIN is also present.
  - magi-head is an offline single-head profiler and is not called by the nodes. The nodes launch build/magi-denoise (runner.py) and, for standalone text encoding, a second Python process running encoder_worker.py.

## What the fork added (vs 7ffebb5)

- Modified: .gitignore, README.md, __init__.py, backend/pipeline.py, backend/w4a8_ops.py, nodes.py. Added: native C++/CUDA engine (native/), runner.py, encoder_worker.py, build.sh, probe.sh, examples, benchmarks, tests, backend/trace.py, backend/moe_*.py, backend/*rotation*.
- Removed: upstream download_models.py, cli_test.py and upstream example workflows.
- runner.py: subprocess.Popen of the local build/magi-denoise with an argument list (no shell), and of sys.executable encoder_worker.py. Reads JSON event lines from stdout. Temporary directories for safetensors inputs/outputs. Sets CUDA_VISIBLE_DEVICES and LD_LIBRARY_PATH for the child.
- encoder_worker.py: loads the local Qwen W4A8 encoder and writes embeddings as safetensors. No network.
- __init__.py registers a models/magi2 folder with ComfyUI. No downloads.
- backend/cuda_rotation.py can compile backend/rotate256.cu with PyTorch NVRTC, but only tests call it; the Q3 path does not.
- Upstream subprocess use in backend/native/references.py and text_encoder.py (ffmpeg for reference media) is unchanged.

## Checks

- Network: no requests, urllib, httpx, aiohttp or socket use in node code. The only urllib use is benchmarks/rtx-5090-quality/quality_eval.py, a standalone scoring script that downloads CLIP, DINO, aesthetic and MUSIQ weights when run by hand; it is not imported by the nodes and is not in the release archive. No telemetry.
- Hardcoded URLs: only documentation links and licence headers.
- Install hooks: no setup.py, pyproject.toml, postinstall or pip hooks. requirements.txt lists comfy-kitchen, transformers, diffusers, einops, imageio[ffmpeg], soundfile, pydantic, safetensors, Pillow, huggingface-hub with minimum versions only (same list as upstream).
- build.sh: runs cmake and cmake --build only; checks nvcc exists; no downloads. native/CMakeLists.txt: find_path for nlohmann/json.hpp, find_package CUDAToolkit 12.8, Torch and OpenSSL; no FetchContent, ExternalProject or download. README build steps include "sudo apt-get install build-essential cmake libssl-dev nlohmann-json3-dev".
- Obfuscation: no eval, exec, base64, marshal or dynamic imports of remote code.
- Hidden auto-downloads: none. Tokenizers load with local_files_only=True. The Qwen/Qwen3.5-27B tokenizer configs have no auto_map, and the repo has no .py files, so no remote code.
- Workflow JSON: API-format graphs using only AtomicMagi2Encode, AtomicMagi2Sampler, AtomicMagi2Decode, AtomicMagi2Probe and ComfyUI core CreateVideo/SaveVideo. No URLs, no custom loaders.
- Weights format: all 41 W3A8 shards and audio_latent_stats.safetensors are safetensors (headers read by range request; metadata names base sand-ai/MAGI-2 at b2622a9d). No .bin/.pt/.ckpt in the HF repo. HF SHA256SUMS (sha256 e6ba0dee02f08dc5fb3deb96ae93503feab27ee0fec79cdf525fda5549dc0ffd) lists the 41 shards and matches the repo copy.
- Pickle: the audio decoder earlab/EAR_VAE pretrained_weight/ear_vae_44k.pyt (591 MB, sha256 0362dc7e96566869747dbe079b0a6d71c090b0a3a5d5077779e7be17c096d9d5) is a zip-format torch checkpoint. backend/native/ear_vae.py line 328 loads it with torch.load(..., weights_only=False), which turns off the safe unpickler. The file is unchanged from upstream. The pickle stream was disassembled with pickletools without executing it: the only globals are collections.OrderedDict, torch.FloatStorage and torch._utils._rebuild_tensor_v2, all on the weights-only allowlist. backend/pipeline.py line 847 also uses weights_only=False, but only for resume checkpoints and only when save_resume_checkpoint is on; the Atomic nodes never enable it. backend/native/vae2_2.py torch.load (Wan 2.2 VAE, image-to-video only) is not used by the text-to-video graphs.

## Hardware fit (16 GB Blackwell card)

- Authors' 12 GB RTX 5070 run (benchmarks/rtx-5070-q3): 11m 23s per 5.2 s clip, peak 7.80 GiB VRAM, graph peak 27.12 GB host memory, setup peak 46.63 GB including file cache, 3.11 TB read from a drive measured at 6.6 GB/s. Settings: ram_cache_gib 12, pinned_cache_gib 12, vram_cache_gib 0.
- Output: 640x352, 65 frames, 12.5 fps, 44.1 kHz stereo.
- Disk: about 214.7 GB transformer + 18.25 GB text encoder + 0.43 GB TurboVAED + 0.59 GB EAR VAE + tokenizer files, about 234 GB plus headroom.
- A PCIe 3.0 platform reads slower than the authors' drive, so expect longer runs.
- Prebuilt binaries are SM 120 only.

## Safety recommendations

1. Pin the node to commit 60fdb0195c8472b31000d41ad75df84dba3e19aa and the archive to SHA256 a061d49e9a1a882110caf1eab80d68f2ff53b268984b122450383745cb4cba58; verify the three binary hashes above and the 19 engine checksums.
2. Pin weights to HF revision 2476fcfcbb61c291b21a4711d5c9f92535259917 (or 9ccfc8b9, identical weights) and verify with the repo SHA256SUMS. Pin companion files and check their sha256: qwen3.5_27b_w4a8_int.safetensors 418b9f9d3cf36605cb4c2b25449d2e8dc68c3f8ea404d7acbf0622a75dd9c9cb, TurboVAED model.safetensors 7cb0c2478cbfa51d34634a290cbb17b4f8225708370d0f21d3f468d20c542b94, ear_vae_44k.pyt 0362dc7e96566869747dbe079b0a6d71c090b0a3a5d5077779e7be17c096d9d5, audio_latent_stats.safetensors 5a8b278f115f7dc8e4ef2a3a6b3e49037e380383d6c8f2d9e715eaa44098ff2d.
3. Use the prebuilt archive rather than a source build: the documented build needs sudo apt-get and a CUDA 12.8 toolkit, and the archive sources match the tagged source exactly. Residual risk: the binaries were uploaded by a person and not built by CI; matching sources do not prove the binaries were built from them. Running offline limits what a tampered binary could do.
4. Install into a separate ComfyUI environment, not the shared one. No sudo.
5. Handle ear_vae_44k.pyt safely: verify its sha256, then scan it with picklescan or a static pickle opcode listing before first load; optionally convert it to safetensors. Keep PyTorch 2.6 or newer.
6. Do not run benchmarks/rtx-5090-quality/quality_eval.py (it downloads scoring models).
7. Run offline: firejail --net=none, or unshare -rn with loopback brought up (ip link set lo up) inside the namespace, and submit the API graph from inside the same namespace.
8. Use the RTX 5070 Ti only (SM 120). Non-commercial test content only, per the licence.
9. Check free disk (about 234 GB plus headroom), glibc >= 2.38, GLIBCXX_3.4.32, driver support for CUDA 12.8, and measure disk read speed before downloading.
