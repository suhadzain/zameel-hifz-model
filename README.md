# Zameel Hifz recitation model

The speech model the Zameel app uses to check Quran recitation **on the phone**, offline. Recordings never leave the device.

| File | Size | SHA-256 |
|---|---:|---|
| `ggml-q8_0.bin` | 81,768,585 bytes (82 MB) | `72194195f7d280adebec57acf2c6e01e209484322ec1cec21c275a3c0b1e3d77` |

Download: see [Releases](../../releases) (`v1`).

## Source and changes

This is a converted copy of [`tarteel-ai/whisper-base-ar-quran`](https://huggingface.co/tarteel-ai/whisper-base-ar-quran) (revision `fa07a8388b0a3969473357a48146320dd8cfbd36`), licensed under the Apache License 2.0 (see `LICENSE`).

Changes made:

1. Converted from PyTorch to ggml with whisper.cpp v1.8.2 `models/convert-h5-to-ggml.py`. The generation `max_length` in `config.json` was set to 448 (`max_target_positions`) for the conversion, as whisper.cpp requires.
2. Quantised to `q8_0` with whisper.cpp's `quantize`.

The weights are otherwise unchanged. Run it with [whisper.cpp](https://github.com/ggml-org/whisper.cpp) (MIT), language `ar`.

## Check the file

```sh
shasum -a 256 ggml-q8_0.bin      # macOS / Linux
certutil -hashfile ggml-q8_0.bin SHA256   # Windows
```

The result must match the hash above; the app refuses any other file.

It checks words, not tajweed, and is not a substitute for a teacher.
