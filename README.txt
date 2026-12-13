MY CHAT AI v8 — OFFLINE PWA PACKAGE

CONTENTS
- index.html: the app
- sw.js: offline app-shell service worker
- manifest.webmanifest and icons: installable PWA metadata
- Your v7 data is retained in the same browser storage key.

IMPORTANT FIRST-TIME SETUP
1. Host this folder on an HTTPS static host (for example, your own GitHub Pages site).
   Service workers and PWA installation do not work from a file:// URL.
2. Open the HTTPS site in Chrome on Android.
3. Load the neural model while online. The selected model is
   onnx-community/Qwen2.5-0.5B-Instruct with 4-bit quantization.
4. Wait until the app says the model is loaded. Keep enough free storage and avoid
   clearing the browser's site data. Browser storage can still be evicted by the OS.
5. Use Chrome's menu > Add to Home screen / Install app.
6. Test once in airplane mode. The shell should open offline; neural generation
   works offline only if every required model/runtime asset has remained cached.

LIMITATIONS
- This package does not contain the hundreds-of-megabytes model weights.
- First model setup requires internet access.
- The browser must support the required WASM/WebGPU features and have enough RAM.
- WebGPU is attempted first; WASM is used as a fallback.
- The app is private to this browser profile. Export a JSON backup to move your
  conversations and knowledge to another browser/device.
- Do not clear site data if you want to retain the model cache and app data.

If the browser evicts model files, reconnect and load the model again.
