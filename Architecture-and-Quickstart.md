# YomiTanDesktop Wiki — Architecture & Quickstart

## OCR & Lookup Pipeline

1. **Region Capture:** Global hotkey or hover trigger grabs the screen region under the cursor.
2. **Pre-Processing & Neural OCR:** Optional Real-ESRGAN x4 upscale followed by CPU ONNX text detection & Japanese character recognition.
3. **Dictionary Rendering:** Feeds extracted Japanese text directly into the embedded Yomitan lookup engine.

Download the latest portable Win64 build from [Releases](https://github.com/ShinraBanshouNoRyuushin/Yomitan-Desktop/releases/latest).
