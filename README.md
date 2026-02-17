# transcriber

Transcriber webui for Google Colab — run [Qwen3-ASR-1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) speech recognition with a Gradio web UI.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EENprofiel/transcriber/blob/main/Qwen3_ASR_Colab.ipynb)

## Features

- **52 languages & dialects** — automatic language identification and transcription
- **One-click Colab setup** — runs on the free T4 GPU tier
- **Public Gradio URL** — accessible from any device via a share link
- **Optimized for Colab** — float16 precision, FlashAttention 2, memory-safe batch size
- **Supports common audio & video formats** — upload .m4a, .mp3, .wav, .flac, .ogg, .aac, .wma, .mp4, .webm, .mkv files

## Quick Start

1. Click the **Open in Colab** badge above.
2. In Colab, go to **Runtime → Change runtime type → GPU** (T4 recommended).
3. Run all cells. The last cell starts the Gradio demo and prints a public URL.
4. Open the public URL to upload audio and transcribe.

## What's Inside

| File | Description |
|---|---|
| `Qwen3_ASR_Colab.ipynb` | Google Colab notebook that installs dependencies, loads the model, and launches the Gradio demo |

## Model

This project uses **[Qwen3-ASR-1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B)** by the Alibaba Qwen team. The model is loaded via the [`qwen-asr`](https://github.com/QwenLM/Qwen3-ASR) Python package with the `transformers` backend.

## GPU Requirements

| GPU | VRAM | Status |
|---|---|---|
| T4 (Colab free) | 16 GB | ✅ Supported (float16) |
| L4 / A100 | 24–80 GB | ✅ Supported |

## License

This project is provided as-is. The Qwen3-ASR model is released under the [Apache 2.0 license](https://github.com/QwenLM/Qwen3-ASR/blob/main/LICENSE).
