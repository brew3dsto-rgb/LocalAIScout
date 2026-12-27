# Static audit: PortraitOrbit / portrait-acting-studio (HF Space)

Audit date: 2026-12-27 (ET). Static review only. No repository code, JavaScript, WebAssembly or model file was executed. Nothing was published or pushed.

## Sources

- X post: https://x.com/rafaelcaricio/status/2136506513988685832 (2026-12-25 11:57 AM ET). Text: "New ultra-realistic eyes version published. You can look and play with it yourself at" + Space link + 12 s video.
- Earlier author post: https://x.com/rafaelcaricio/status/2135379253915009139 (2026-12-22). "1.2M rig-bound neural 3D Gaussian splats + Google GNM v4 + 16 asymmetric micro-acting bases ... running at 60 FPS WebGL 2 with live in-browser webcam tracking."
- Space: https://huggingface.co/spaces/rafaelcaricio/portrait-acting-studio (static SDK, 56 likes)
- Related Space by the same author: https://huggingface.co/spaces/rafaelcaricio/ines-3d (created 2026-12-26; same Hybrid Track 4 technique, different portrait; ships LICENSE + NOTICE)
- Rig model upstream: https://github.com/google/GNM (Apache-2.0)

## Clone and revision

- Cloned with GIT_LFS_SKIP_SMUDGE=1 into audits/portrait-acting-studio/space.
- HEAD: 67d026ebaf4284fae4d000a148d8f28856e8f297, 2026-12-25 12:03 PM ET, "Vary strand stiffness and separate free locks under the bun".
- History: 9 commits, first 2026-12-22 08:47 AM ET ("initial commit"), last 2026-12-25 12:03 PM ET. Space age about 5 days at audit time.
- Total size with LFS content: about 242 MB (242,420,663 bytes).
- LFS pointers: 29 files. All 29 were downloaded separately into audits/portrait-acting-studio/lfs/ and every SHA-256 matched its LFS pointer.
- .gitattributes marks *.bin, *.wasm, *.png (some), *.jpeg, *.task, and the Track4 *.rgba / *.sh2 files as LFS. .spz and .glb are also stored as LFS here.

## Backing repository

- GitHub rafaelcaricio: account created 2009-07-22, 256 public repos, 445 followers; long-running developer account (Rust codecs, media tooling, DGX Spark serving recipes).
- Listed all public repos: none named for PortraitOrbit, portrait acting, GNM or 3DGS.
- GitHub repo and code search for "PortraitOrbit", "portrait-acting-studio", "gnm v4": no repository by this author. Code hits for "PortraitOrbit" are unrelated portfolio sites.
- Hugging Face rafaelcaricio: account created 2022-09-06; 1 model (nemotron-twotower-nvfp4), 0 datasets, 4 static Spaces (portrait-acting-studio, ines-3d, macroduck-simulator, microduck-jepad-simulator).
- Conclusion: no public source or training/fitting pipeline. The Space ships only a built front end (Vite-style hashed bundle assets/index-Niyw0Foh.js, 4.58 MB) plus baked assets. The bundle still mentions author-side paths that are not published (scripts/live_gnm_webcam_server.py, outputs/track3_web/, outputs/track4_web/).

## Licence

- README frontmatter: license: apache-2.0. No LICENSE or NOTICE file in this Space.
- gnm_v4_landmark_solver.json declares "license": "Apache-2.0" for the Google GNM Head v4.0 solver data; google/GNM is Apache-2.0.
- Bundled third-party code: Three.js r187 (MIT, @license header), Spark 3DGS renderer with its Rust/WASM decoder (embedded base64 WASM, 1.81 MB, magic \0asm), MediaPipe Tasks Vision (Apache-2.0).
- The sibling Space ines-3d includes Apache-2.0 LICENSE and a NOTICE with the MediaPipe Tasks privacy notice and third-party licences. This Space does not, which is a minor Apache-2.0 attribution gap, not a usage restriction.
- Likeness: the portrait is one baked identity (presets file subject label "woman-3d"). Whether it depicts a real person is not stated. Treat exported clips as depicting that identity.

## Provenance / CI

- No releases, no CI workflows, no build scripts, no package.json. Static hosting only. The bundle cannot be tied to public source, so provenance rests on the author's account history.

## What it actually does

- A browser viewer/studio for ONE pre-baked 3D portrait. Default renderer is Hybrid Track 4 (v6b): deforming facial mesh with 4K photographic skin textures plus 3DGS hair, brows and lashes (339,142 hair splats + 27,229 facial micro splats). Track 2 is a 1,208,977-splat neural 3DGS avatar bound to a Google GNM v4 OpenXR head rig (17,821 verts, 68 blendshapes, 16 expression bases).
- Controls: orbit/zoom, camera presets, expression thumbnails (12 presets), face and gaze posing handles, eye contact, keyframe timeline, playback of one bundled 9 s sample acting track (sample_take_01).
- Live Cam (key C): webcam -> MediaPipe Face Landmarker (bundled, runs in browser) -> GNM v4 landmark solver -> drives the SAME baked portrait. It puppets the existing head; it does not build a new one.
- Import: only a 68-channel OpenXR acting-track .json (motion data). No image or video upload, no drag-and-drop, no photo input anywhere in the bundle.
- Export: acting track .json, PNG snapshot, 4 s WebM clip (MediaRecorder, local download).
- Optional second Live Cam engine "Native GNM Metal WS" connects to a loopback WebSocket served by an unpublished author script; macOS Metal only and not included. Irrelevant on Linux; the default engine is in-browser MediaPipe.
- Bring your own portrait: NO. There is no reconstruction path from a photo or video. A reply under the post asks for "a workflow for loading in new faces/hair", which matches this reading.

## Security checks

Network and telemetry
- All asset fetches are same-origin relative paths (/assets/..., /api/models(.json), /api/tracks(.json), /mediapipe-wasm). No XMLHttpRequest in the app bundle, no POST from app code, no analytics SDK, no cookies, no localStorage.
- MediaPipe fallback model: resolveMediaPipeModelUrl() HEADs /assets/track2_web/mediapipe/face_landmarker.task and, only if that fails, falls back to https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task. The local file is present (3,758,596 bytes, zip of 3 TFLite models), so the fallback is not normally used.
- MediaPipe WASM: forVisionTasks("/mediapipe-wasm") uses the bundled local runtime. The library default https://www.gstatic.com/mediapipe/tasks-{task}/1.5.0 is only used when no path is given, which is not the case here.
- MediaPipe usage metrics: assets/vision_bundle-Biw3JzBz.js contains the stock MediaPipe Tasks logger that POSTs performance/usage metrics (protobuf, not camera frames, per the MediaPipe Tasks privacy notice) to https://odml.pa.googleapis.com/v1/log. The logger object is created when a MediaPipe task is created, i.e. when Live Cam starts the Face Landmarker. Only Live Cam loads this bundle. The sibling ines-3d Space says "external diagnostics disabled" and its vision bundle no longer contains the odml endpoint; this Space's bundle still does. Not confirmed at runtime (nothing executed).
- Loopback WebSocket to a native tracker: only if the user selects the optional "Native GNM Metal WS" engine.
- Imported track JSON: if a track carries an audioUrl, the page sets it as the src of an <audio> element, so a crafted track file could make the browser request a remote audio URL. Only relevant for untrusted track files.
- Hosted Space: viewing it on huggingface.co loads from Hugging Face infrastructure. A local copy avoids that.

Code integrity
- No eval(, no new Function, no install hooks, no package manifests, no Python, no shell scripts.
- One long base64 string (2.4 MB chars) decodes to the Spark renderer's WASM module (\0asm header); strings show no URLs or network APIs.
- innerHTML uses are static templates or internal labels/counters; no user-controlled strings found in them.
- Source maps referenced only inside the Spark worker source string; none shipped.

Assets
- Formats: .spz (gzip, NGSP v3: 1,208,977 and 339,142 points, SH degree 2), .glb (glTF 2.0, generated by trimesh, embedded PNGs), raw typed-array .bin/.rgba/.sh2, PNG, JPEG, MediaPipe .task (zip of TFLite), .wasm.
- No .pt/.ckpt/.pth/.pkl/.onnx/.safetensors. Header and marker scan of all .bin/.rgba/.sh2 files found no pickle protocol headers or pickle globals.

## Verdict

clean but phones home
- https://odml.pa.googleapis.com/v1/log: MediaPipe Tasks usage/performance metrics, only when Live Cam starts the Face Landmarker.
- https://storage.googleapis.com (fallback only): MediaPipe face landmarker model, only if the bundled local copy is missing.
- Optional loopback WebSocket only if the non-default native engine is chosen.
- Everything else is same-origin static assets.

## Hardware and workflow fit (16 GB cards, Linux, no sudo)

- Runs in a WebGL 2 browser with hardware acceleration. No CUDA, no Python packages, no install, no sudo. Works the same on the RTX 5070 Ti (sm_120) and RTX 4070 Ti SUPER (sm_89) as long as the browser has working GPU acceleration on Linux.
- Download about 242 MB; GPU memory for ~1.2M splats plus 4K textures is well within 16 GB (estimate, not measured).
- Fully local once cloned (with the Live Cam caveat above). No content filtering in the viewer. No ComfyUI node, no CLI; browser UI only.
- Interface output: PNG / WebM / acting-track JSON of the baked portrait. Could serve as a driving or reference clip for a local video model, but only for this one identity.

## Recommendation

No, not worth testing as a tool for the local stack. It is a polished demo viewer for one pre-baked portrait. It cannot turn your own photo or video into a 3DGS head, and the fitting pipeline is not published. It is fine to open as a demo in a browser, ideally from a local copy with networking disabled.

## Offline first run (local copy)

1. Make sure LFS files are real content, not pointers (git lfs pull, or copy the verified files from the lfs/ folder next to this note).
2. Serve the folder with a static file server bound to loopback, started inside the sandbox, and open it in a browser started inside the same sandbox:
   firejail --net=none python3 -m http.server --bind 127.0.0.1
   or
   unshare -rn sh -c 'ip link set lo up && python3 -m http.server --bind 127.0.0.1'
   (firejail --net=none keeps loopback up; plain unshare -rn starts with loopback down, hence the ip link step.) No sudo needed.
3. Leave Live Cam off if you want to avoid the MediaPipe metrics path entirely; offline it cannot reach Google anyway.

A static audit is not a guarantee: the shipped code is a minified bundle without public source, and runtime behaviour (including whether MediaPipe metrics are actually sent) was not observed.
