# Hey Rider

Hands-free voice control for motorcycle riding on Android 12 and newer. This page only holds the finished app; it updates itself after the first install.

**[Download the newest version](https://github.com/sarakaguru/hey-rider-releases/releases/latest)**: open the `.apk` file on your phone and allow installing from your browser.

The `speech-1` release holds the speech files the app downloads once. They are unmodified copies, apart from being renamed, converted to ONNX and compressed by the sherpa-onnx project:

- [NVIDIA Parakeet TDT-CTC 110M](https://huggingface.co/nvidia/parakeet-tdt_ctc-110m), CC BY 4.0
- [3D-Speaker CAM++](https://github.com/modelscope/3D-Speaker), Apache 2.0
- [Silero VAD](https://github.com/snakers4/silero-vad), MIT

The app is built with [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), Apache 2.0.
