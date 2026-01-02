---
title: Chatterbox Turbo Demo
emoji: ⚡
colorFrom: blue
colorTo: purple
sdk: gradio
sdk_version: 6.0.2
app_file: app.py
pinned: false
license: mit
short_description: Chatterbox Turbo Demo
---

# Chatterbox Turbo TTS Demo

A Gradio web interface for [Chatterbox Turbo](https://huggingface.co/ResembleAI/chatterbox-turbo), a fast text-to-speech model from Resemble AI with voice cloning capabilities.

## Features

- Text-to-speech synthesis with voice cloning
- Upload or record a voice reference (minimum 5 seconds)
- Adjustable parameters: temperature, top-p, top-k, repetition penalty
- Expressive speech tags: `[laugh]`, `[sigh]`, `[cough]`, etc.
- **Voice reference caching** - reusing the same voice file skips reprocessing

## Setup (Mac)

### Requirements
- Python 3.10 (3.11+ may have compatibility issues)
- ~4GB disk space for model weights

### Installation

```bash
# Create virtual environment with Python 3.10
python3.10 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Running

```bash
source venv/bin/activate
python app.py
```

Open http://127.0.0.1:7860 in your browser.

## Mac-Specific Notes

### Device Selection
The app runs on **CPU only** on Mac. While MPS (Metal Performance Shaders) is available on Apple Silicon, testing showed it's actually **slower** than CPU for this model due to unsupported operations causing CPU fallback with data transfer overhead.

### Performance on Mac
- **Generation speed**: ~20-25 tokens/second on M1/M2/M3
- **Total time per request**: ~20-30 seconds depending on text length
- **Voice reference processing**: ~3-5 seconds (first use), instant (cached)

## Voice Reference Caching

The app caches processed voice references to avoid reprocessing the same audio file:

- **First use**: Processes audio, extracts speaker embeddings (~3-5 seconds)
- **Repeated use**: Uses cached embeddings (instant)
- **Cache key**: File path + modification time + size
- **Invalidation**: Automatic when file is modified

Cache is in-memory only and clears on app restart.

## Changes from Upstream

This fork includes modifications to run locally on Mac:

1. **Optional `spaces` import** - The HuggingFace `spaces` module (for ZeroGPU) is mocked when not available
2. **Auto device detection** - Falls back to CPU when CUDA unavailable (MPS tested but slower)
3. **Voice caching** - Added in-memory caching for voice reference processing in `chatterbox/tts_turbo.py`
4. **Fixed Gradio CSS** - Moved `css` parameter from `launch()` to `Blocks()` for Gradio 5.x compatibility

## Expressive Tags

Insert these tags in your text for expressive speech:

| Tag | Effect |
|-----|--------|
| `[laugh]` | Laughter |
| `[chuckle]` | Light chuckle |
| `[sigh]` | Sigh |
| `[gasp]` | Gasp |
| `[cough]` | Cough |
| `[clear throat]` | Throat clearing |
| `[sniff]` | Sniff |
| `[groan]` | Groan |
| `[shush]` | Shushing sound |

## Model Architecture

- **T3**: GPT2-Medium (~520M params) for speech token generation
- **S3Gen**: Flow-matching decoder + HiFi-GAN vocoder for audio synthesis
- **Sample rate**: 24kHz output

## License

MIT. See the [Chatterbox model card](https://huggingface.co/ResembleAI/chatterbox-turbo) for model licensing.
