# Static Security Audit — NikoDemon80/ComfyUI-H3-Motion-Context v1.0.0

- **Repository:** https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context (tag `v1.0.0`, commit `4f4771d`, released 2026-12-25)
- **Author / Repo age:** User `NikoDemon80` (created 2026-02-19, 7 public repos); repo created 2026-08-07 (~1,602 stars).
- **Licence:** GNU General Public License v3.0 (GPL-3.0).
- **Release binaries:** Source-only ComfyUI custom node pack (no compiled release binaries).
- **Dependencies & install scripts:** No `requirements.txt`, `setup.py`, `pyproject.toml`, or `install.py`; standard library + ComfyUI runtime only.
- **Network calls:**
  - **External (user-triggered):** `web/h3_nexus.js` (lines 3962–3985) adds an explicit Civitai lookup button for LoRAs. When clicked, the local ComfyUI server computes the file's SHA-256 hash and the browser sends `fetch("https://civitai.com/api/v1/model-versions/by-hash/<sha256>", { credentials: "omit" })` to fetch trigger words and open the Civitai model page. No background polling or telemetry.
  - **Local:** `nexus_llm.py` talks to a user-configured local OpenAI-compatible chat endpoint (or spawns a local `llama-server` binary). Configuration is stored in local preferences, never read from untrusted workflow JSONs, and binary execution is restricted to `llama-server` outside uploadable directories. Includes `csrf_guard.py` with unit tests.
- **Obfuscation / eval / pickle:** No obfuscated code or hidden auto-downloads. `eval`/`exec` only appears in unit tests (`tests/_separate_test.py`). Uses `np.load(..., allow_pickle=False)`; zero `torch.load` / pickle weight loading.
- **Verdict:** `clean but phones home` (browser contacts `civitai.com` only when the user clicks the LoRA hash lookup button in the Nexus UI; optional local `llama-server` / OpenAI-API calls when Story/Enhancer is configured).
- **Note:** Code was statically inspected on an isolated box and never executed. A static audit is not a guarantee. Start offline first (`firejail --net=none` or `unshare -rn`).
