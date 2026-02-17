# Copilot Instructions for `transcriber`

## Repository Overview

This is a small Python repository that provides a **Google Colab notebook** for running [Qwen3-ASR-1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) speech recognition with a public Gradio web UI.

**Key files:**

| Path | Purpose |
|---|---|
| `Qwen3_ASR_Colab.ipynb` | Google Colab notebook: verifies GPU, installs deps, launches demo |
| `custom_demo.py` | Standalone Gradio demo script with extended audio format support |
| `README.md` | User-facing documentation |
| `.gitignore` | Standard Python + Jupyter ignores |

There are **no tests**, **no build system**, **no CI pipeline**, and **no package configuration** (e.g., `setup.py`, `pyproject.toml`). The project is intentionally minimal.

## Languages & Frameworks

- **Python 3** (`custom_demo.py`)
- **Jupyter Notebook** (`.ipynb`)
- **Gradio** for the web UI
- **PyTorch** (float16 on T4, bfloat16 on L4/A100)
- **`qwen-asr`** PyPI package (`Qwen3ASRModel`)
- **`flash-attn`** for memory-efficient inference (compiled with `MAX_JOBS=2` on Colab)
- **`scipy`**, **`numpy`** for audio processing

## Architecture

The Colab notebook (`Qwen3_ASR_Colab.ipynb`) follows a 3-step pattern:

1. **Verify GPU** – runs `nvidia-smi`, exits if no GPU found.
2. **Install dependencies** – installs `qwen-asr`, then `flash-attn` with `MAX_JOBS=2`.
3. **Launch demo** – downloads `custom_demo.py` from the `main` branch via `curl`, then runs it with T4-safe settings (`float16`, `flash_attention_2`, `max_inference_batch_size=4`).

`custom_demo.py` is a self-contained script that:
- Parses CLI args (`--asr-checkpoint`, `--backend`, `--backend-kwargs`, `--share`, etc.)
- Loads `Qwen3ASRModel` from the `qwen-asr` package
- Builds a Gradio `Blocks` UI and launches it

## GPU / dtype Constraints

| GPU | VRAM | dtype |
|---|---|---|
| T4 (Colab free) | 16 GB | **`float16`** (bfloat16 not supported on T4) |
| L4 / A100 | 24–80 GB | `bfloat16` or `float16` |

Always use `float16` (not `bfloat16`) in Colab/T4 examples and tests.  
`max_inference_batch_size` should be `4` for T4 to avoid OOM.  
`flash-attn` must be compiled with `MAX_JOBS=2` on Colab to avoid RAM OOM.

## Supported Audio/Video Formats

`.m4a`, `.mp3`, `.wav`, `.flac`, `.ogg`, `.aac`, `.wma`, `.mp4`, `.webm`, `.mkv`

These rely on Gradio's built-in `gr.Audio` component defaults.

## Making Changes

- **No build step required.** `custom_demo.py` is plain Python; verify syntax with `python -m py_compile custom_demo.py`.
- **No test suite.** There are no automated tests. Validate logic changes by reading the code carefully.
- **Notebook changes**: edit `Qwen3_ASR_Colab.ipynb` as JSON (it is a standard `.ipynb` file). Keep cell IDs stable. Do not add `.ipynb_checkpoints/` files.
- **Dependency versions**: do not pin or change `qwen-asr` or `flash-attn` versions unless explicitly asked; the notebook uses `-U` (latest).
- When updating `custom_demo.py`, the Colab notebook will automatically pick up the change on the next run (it fetches `main` branch via `curl`).

## Linting

There is no linter configured. If you want to check Python syntax:

```bash
python -m py_compile custom_demo.py
```

## What to Avoid

- Do not add a `setup.py` or `pyproject.toml` unless explicitly asked.
- Do not add CI/CD workflows unless explicitly asked.
- Do not change the `dtype` default from `bfloat16` to `float16` in `_default_backend_kwargs` (in `custom_demo.py`) — this function sets defaults for `Qwen3ASRModel`, and T4-specific dtype is passed via `--backend-kwargs` in the notebook, not as the code default.
- Do not add new audio format handling in `custom_demo.py`; format support is handled transparently by Gradio.
