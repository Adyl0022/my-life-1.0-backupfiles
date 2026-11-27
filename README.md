# My Life 1.0 backup files

Backup download files for the My Life 1.0 app. The app downloads these files only if the main source is not reachable.

## Hafazan Check model

`ggml-quran-base-q5_1.bin` (about 57 MB) is in this repository (root folder).

This is not My Life 1.0 code. It is the work of others, shared under the Apache License 2.0:

- Source model: [tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran) by Tarteel AI (Apache License 2.0).
- Base model: [OpenAI Whisper base](https://github.com/openai/whisper) (MIT License).
- Changes: converted to the whisper.cpp ggml format and quantized to q5_1. No other changes.

SHA-256 of `ggml-quran-base-q5_1.bin`:
`acc1f03c8b1468b674b4fab50e0b2312cff982ba0001cd16fe36ca23862b6536`

See `NOTICE.txt` and `LICENSE-Apache-2.0.txt`.
