# Video Motion Lab

[Open the app](https://elik646.github.io/video-motion-lab/)

Made with GPT 6.3 Astra. **For entertainment purposes only.**

Choose a video and pause on a clear frame. Click a face or upper torso to track that person, or select **Unlock** to return to the two automatic tracks. The app can check up to eight faces per sample. Click another face to change your selection.

- **Motion analysis** shows facial landmarks, shoulder angles, and a movement timeline with CSV export. The simulated lie meter is fictional. It cannot determine honesty.
- **Lip reading** estimates English, Russian and French speech from video alone in segments up to 20 seconds. Choose one speaker or two. The optional **Use audio** switch transcribes the soundtrack into a single transcript in the selected language. It starts off. Review and edit the words before using local speech playback. The estimates can contain words nobody said.
- **Compare** displays the two automatic movement tracks on the same timeline.

Use videos you have permission to analyze. Tracking can fail when people cross, leave the frame, or appear small. Never use these results as evidence about anyone.

## Privacy and downloads

Videos are processed in the browser. The app does not upload them. GitHub Pages serves the app and tracking models. On first use, visual speech downloads about 203 MB for English or 1.2 GB for Russian and French. The latter requires substantial browser memory. The optional audio mode loads Whisper Tiny separately. Runtime files come from jsDelivr and model weights from Hugging Face. Speech playback requires a local voice for the selected language.

## Running locally

Serve the repository root over HTTP on localhost, for example with `npx serve .`. The static site needs no build step or API key. GitHub Pages serves the root of the main branch.

## Credits

- [MediaPipe](https://github.com/google-ai-edge/mediapipe) Tasks Vision, Face Landmarker, Pose Landmarker Lite and adapted face geometry. Apache 2.0.
- [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) by Microsoft. MIT.
- [Auto-AVSR English lip-reading model](https://huggingface.co/eschmechel/auto-avsr-lrs3-vsr-int8-onnx) by Ma et al., quantized by eschmechel. The model is restricted to noncommercial research use. This repository does not include its weights.
- [MultiVSR](https://github.com/Sindhu-Hegde/multivsr) via the [Liplight runtime](https://github.com/AyaBochman/liplight/tree/1e15070d87386b0090f2622043f0fa8bf6f44175/multi) for Russian and French visual speech.
- [Whisper Tiny](https://huggingface.co/Xenova/whisper-tiny) via Transformers.js for optional audio transcription.
- [English word pair counts](https://norvig.com/ngrams/) by Peter Norvig, adapted for alternate readings.

See How it works in the app for license texts and measurement details.
