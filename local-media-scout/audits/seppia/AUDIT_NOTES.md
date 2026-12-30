# Audit: sfumato-ai/seppia v0.8.7

- **Repo:** https://github.com/sfumato-ai/seppia (created 2026-12-02; 618 commits; same organisation as tela; about 1,300 stars)
- **Release:** v0.8.7 (2026-12-29 15:34 UTC); v0.8.6 on 2026-12-27.
- **Licence:** Business Source License 1.1 (BSL 1.1) with an additional use grant for individuals, non-commercial use, and businesses under USD 1M total finances.
- **Release binaries:** CI-built (GitHub Actions release.yml on ubuntu-22.04 and Windows runners, SHA256SUMS, softprops release action). Linux cu128 and cu134 tarballs with sm_86, sm_89 and sm_120 fatbins.
- **What it is:** single-binary C++20/CUDA large language model (LLM) inference engine and OpenAI-compatible server. Loads GGUF, safetensors, NVFP4, FP8, EXL3; vision projector (mmproj) support; speculative decoding (DFlash2, MTP); 2-bit KV-cache option (`--quant kv=seal2`); `--vram-budget` for small cards.
- **Network calls found:**
  - Server listens on 127.0.0.1 by design (src/serve).
  - **Remote image URLs:** when a chat request contains an http(s) image URL, the server fetches it (src/serve/media.cpp, chat.cpp; option allow_remote_urls is on unless disabled). Send images as base64 data URIs instead, or run offline.
  - `seppia bench` downloads a public benchmark dataset from huggingface.co via curl (src/cli/bench_suite.cpp). Only on that command.
  - install.sh downloads the release tarball from GitHub releases.
  - Hugging Face model ids are resolved only from the local Hugging Face cache (src/weights/io/checkpoint.cpp); no hub download code.
  - "telemetry" in src/serve is local GPU metrics through NVML for the /metrics endpoint; nothing is sent out.
  - The opencode helper only embeds a prompt template that mentions opencode.ai; it does not connect anywhere.
- **Install-time scripts:** CMake has no FetchContent/ExternalProject/file(DOWNLOAD); third-party code is vendored.
- **Obfuscation / eval:** none; base64 is used for image data URIs and tokenizer files.
- **Weights:** no model weights in the repo; .bin files are HTTP/BPE fuzz-test corpora.
- **Verdict:** **clean but phones home** — fetches remote image URLs that clients put in chat requests, downloads a benchmark dataset on `seppia bench`, and install.sh downloads the release. Nothing else.
- Static audit only; code was read, not run. Not a guarantee.
