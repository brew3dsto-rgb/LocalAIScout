# Audit: sfumato-ai/tela v0.6.2 and v0.6.3 (diff audit from v0.6.1)

- **Repo:** https://github.com/sfumato-ai/tela (created 2026-11-29; active organisation, same authors as the sibling LLM engine seppia)
- **Releases:** v0.6.2 (2026-12-29 23:21 UTC), v0.6.3 (2026-12-30 04:22 UTC). 32 commits since v0.6.1, 412 files changed.
- **Licence:** Business Source License 1.1 (BSL 1.1), unchanged; free for individuals and small businesses under its usage grant.
- **Release binaries:** CI-built (GitHub Actions release workflow, SHA256SUMS published). Linux cu128 and cu134 tarballs plus a separate W4A4 library.
- **What changed:** new async HTTP server (Server v2) vendored from seppia, with image/video endpoints, server-sent-event (SSE) image previews and cancel-on-disconnect; dynamic AdaLN table rank for EverWorld-Omni checkpoints; decode-time downscale and variable-frame-rate timing; model-agnostic LoRA gating by sigma range and block range; first shared building blocks for MAGI-2 support; multi-GPU ring and spill fixes; LLM tokenizer unified with seppia's.
- **Network:** no new outbound code. The vendored server code only listens; seppia's remote-image URL fetcher was not brought into tela. The existing optional URL model download (native/src/core/fetch.cpp), the preview-decoder fetch and install.sh tarball download are unchanged.
- **Install-time scripts:** none new; changed Python files are CI/test gate scripts under scripts/, not run at install.
- **Obfuscation:** none; base64 is used only to return generated images in API responses.
- **Weights:** tela loads safetensors/GGUF; no pickle loading added.
- **Verdict:** **clean but phones home** — only on optional URL model downloads, the preview-decoder fetch, or install.sh fetching the release tarball. With local model paths it makes no outbound connections.
- Static audit only; code was read, not run. Not a guarantee.
