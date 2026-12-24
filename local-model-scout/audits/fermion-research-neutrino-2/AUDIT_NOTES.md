# Static Security Audit: FermionResearch/Neutrino-2 (fermion-research 0.3.27)

- **Date:** 2026-12-24 (America/New_York)
- **Target:** [FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) and its required PyPI runtime `fermion-research==0.3.27` (`fermion_research-0.3.27-cp312-cp312-manylinux_2_28_x86_64.whl`, 18.30 MB)
- **Method:** Static inspection only (PyPI wheel unpacked to a temporary directory and inspected; `github.com/fermionresearch/phonon` cloned read-only and removed; no code or install scripts executed). **A static audit is not a guarantee.**

## Verdict: `rejected`

## Findings
1. **Closed-source prebuilt native GPU binaries (blocker):** The Linux wheel ships 10 compiled, closed-source native `.so` libraries for Neutrino-2 GPU inference (`fermion/_neutrino2/_gpu/_batch.cpython-312-x86_64-linux-gnu.so`, `_codec`, `_consts`, `_draft`, `_lora`, `_model`, `_serve`, `_unpack`, `backend`, and `native/libneutrino2_gpu.so`), plus numerous prebuilt CPU/ASR `.so`/`.dylib`/`.dll` libraries. No corresponding source code repository exists for Neutrino-2's runtime (the linked GitHub repository `fermionresearch/phonon` covers only their Phonon speech model).
2. **Proprietary weight container with no open-runtime fallback:** `neutrino-2-server.weights` (4.80 GB) is a custom binary format that cannot be loaded in `llama.cpp`, `vLLM`, `SGLang`, or standard `transformers`/`safetensors` loaders; running the model requires executing the unaudited prebuilt binaries above.
3. **Dependencies:** Requires `torch>=2.5`, `transformers>=5.0`, `huggingface_hub>=0.23`, `tokenizers`, `safetensors`, `zstandard`, `scipy`, `soundfile`.

## Recommendation
Do not recommend until either the native runtime source is open-sourced for inspection or standard GGUF/safetensors weights are released for an open inference engine.
