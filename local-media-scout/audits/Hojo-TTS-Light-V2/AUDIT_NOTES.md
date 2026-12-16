# Hojo-TTS-Light-V2: static audit 2026-12-16

- Repo: https://github.com/HojoAI/Hojo-TTS-Light-V2 (Apache-2.0). Weights: https://huggingface.co/HojoAI/Hojo-TTS-Light-V2 (Apache-2.0 tag, created 2026-12-11).
- Repo created 2026-12-10 11:03 PM ET; latest commit 80f43bd 2026-12-15 6:29 AM ET; 18 commits. Owner account since 2026-04 with 7 public repos and earlier TTS/ASR model releases on Hugging Face.
- Release binaries: none. The README still carries an author note that licence coverage for the V2 code and weights is to be confirmed.
- What it does: 80M-parameter streaming text-to-speech with zero-shot voice cloning from a reference recording, English and Mandarin. CUDA path (PyTorch) and CPU path (ONNX Runtime).
- Method: static read; import graph traced from infer.py. Nothing was installed or run.

## Findings
- Inference path (infer.py and 15 imported files): no network, sockets, subprocess, eval/exec or base64.
- The official V2 weight package on Hugging Face is all safetensors (plus ONNX for CPU).
- utils/infer_qwtts_rvq.py (imported by infer.py) has one torch.load(weights_only=False), a pickle load, for a checkpoint path; only point it at the official safetensors package.
- Training/codec code not used for inference loads pickle checkpoints and pulls facebook/w2v-bert-2.0 from Hugging Face; a logging helper reads the local hostname. Not on the inference path.
- download_model_from_hf.sh runs hf download for the weights (one-time, huggingface.co).
- requirements.txt: all versions pinned, well-known packages (numpy, soundfile, safetensors, transformers, sentencepiece, absl-py, tqdm, onnxruntime, peft, lightning). PyTorch 2.7.1 cu128 is installed separately.

## Verdict: clean (weights download is a one-time manual step). A static audit is not a guarantee.
