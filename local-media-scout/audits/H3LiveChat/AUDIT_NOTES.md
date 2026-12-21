# Audit: dragonsn/H3LiveChat v0.6.1 (2026-12-21)

Static audit on an isolated box (code read, never executed). **A static audit is not a guarantee.**

- **Repo:** https://github.com/dragonsn/H3LiveChat (HEAD `5010b2f`, 2026-12-21; created 2026-12-19, 1 star). X: https://x.com/ai_hakase_/status/2134977200038326406
- **Licence:** Apache-2.0
- **Release assets:** Windows portable ZIP plus file list

## Findings
- Local voice-driven video avatar: speech recognition, an LLM director, and MiniMax H3 through a tela fork generate voice and video together.
- **Platform:** README and launchers are Windows x64 only (`.cmd` / `.ps1`), with a pinned Windows tela fork build. No Linux support documented.
- **Network:** default LLM endpoint is the hosted `api.deepseek.com`; optional Feishu API URLs; model download scripts fetch from Hugging Face and GitHub.

## Verdict: skipped (Windows-only; hosted LLM default)
Not reported because it does not meet the Linux requirement.
