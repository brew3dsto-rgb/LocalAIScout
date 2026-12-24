# Diff audit 2026-12-24: v1.3.5 (`v1.3.4..v1.3.5`)

- Repo: https://github.com/Lightricks/LTX-Desktop (release `v1.3.5`, commit `c2663dd`, 2026-12-24)
- Scope: Adds queue pause/resume with "Run this image now" priority override, Multiple Subject Reference multi-shot script enhancement with `@` image chips, and opt-in local Qwen 3.5 9B prompt enhancement in Settings > Models.
- Findings: Diff introduces no new telemetry domains, obfuscated code, or unexpected network endpoints beyond the app's existing opt-in Hugging Face model downloads and update checks. Release binaries are built by GitHub Actions CI.

## Verdict: clean but phones home (opt-in Hugging Face model downloads and app update checks, unchanged from v1.3.4). A static audit is not a guarantee.
