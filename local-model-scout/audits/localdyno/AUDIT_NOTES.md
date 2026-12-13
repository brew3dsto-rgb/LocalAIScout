# ZReich/localdyno HEAD 8781154 (2026-12-13 2:23 AM ET) static audit

Static audit only: code was read on the box, never run. A static audit is not a guarantee.

**Verdict: clean but phones home** (all network use is opt-in; nothing automatic)

## What it is
Rust proxy (Apache-2.0 declared; the LICENSE file is a shortened 104-line Apache text that GitHub cannot identify, so the licence is unclear) that sits between a coding agent and a local engine (llama.cpp, vLLM, SGLang, ExLlamaV3) and wraps requests in multi-step "strategy" pipelines, plus a community registry of benchmark receipts and a 15-tool MCP server. Created 2026-12-10, 0 stars, one submitter, shallow clone shows a single squashed commit by an unnamed author, so there is no history to review. Headline numbers in the README (211 "verified wins", 127.5M tokens) are self-reported and unreproduced.

## Scope read
Shallow clone (depth 1, hooks disabled). 810 files: 61 .rs, 418 .json receipts, 289 .yaml strategies, 2 .py. Read Cargo.toml/Cargo.lock, SECURITY.md, and every file touching network, process, git or gh calls (src/proxy.rs, sync.rs, scout.rs, rig.rs, mcp.rs, certify.rs, openai.rs, scripts/).

## Checks
- **Prebuilt binaries / pickle:** none. No .so/.dll/.exe/.pt/.pkl. Largest file is a 16 MB docs/data/hub.json index.
- **Install hooks:** no build.rs, no setup.py, no install scripts. 211 crates in Cargo.lock, all from crates.io, no git dependencies. Main deps: axum, tokio, reqwest (rustls), serde, clap.
- **Proxy network:** binds loopback by default (warns when bound wider without an admin token). Outbound calls go to the configured upstream engine URL(s) only.
- **Phones home (opt-in):**
  1. `--hub-url` / `POST /dyno/sync` / MCP `localdyno_sync_hub` download registry manifests from a remote hub (for example raw.githubusercontent.com). Custom sync URLs need `--allow-custom-sync-url`.
  2. `scout` / MCP `localdyno_scout_repos` call the GitHub API and silently reuse `GITHUB_TOKEN`, `GH_TOKEN` or `gh auth token` to raise the rate limit. The token is only sent as a Bearer header to GitHub, but it is credential access you did not explicitly grant.
  3. `localdyno_submit` shells out to git and gh to commit, create a branch and open a pull request. Never auto-run; it needs an explicit call.
- **Telemetry/analytics:** none found. "Telemetry" in the source is the pipeline's own counters (avoided upstream calls), kept in memory. SECURITY.md states zero outbound requests except the configured upstream and an opted-in hub.
- **Obfuscation:** none. The only exec is `scripts/code_sandbox_eval.py`, which runs model-written code against tests for the eval harness (isolated interpreter, scrubbed env, throwaway dir, timeout; the script itself says it is not a container boundary).
- **Privacy gate:** `src/privacy.rs` rejects home paths, LAN IPs and token-shaped strings in submitted receipts.

## Caveats
- It rewrites prompts and can fan one request into several upstream calls, so it changes outputs and multiplies token use. That is a quality and cost question, not a security one.
- Very new, unreviewed, single author. Treat as an experiment: run it only on loopback, do not export GITHUB_TOKEN into its environment, and skip the submit and scout tools unless wanted.
