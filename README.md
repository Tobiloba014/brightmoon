# Brightmoon

Brightmoon is a small local wrapper around TRIBE v2. It runs the direct feature-extraction path for text, audio, and video, then lets you save and explore the model outputs.

Text is sent directly through the text feature model. Brightmoon does not convert text to speech and transcribe it back.

## What it does

- Runs the TRIBE v2 brain model with direct text, audio, and video features.
- Saves regional time series, cortical vertex predictions, and captured latent vectors.
- Provides a command-line interface and a local Streamlit viewer.
- Offers user-directed comparison and similar-time-point operations. It does not assign psychological meanings to output values.

## Install

Create and activate a Python 3.11 or 3.12 environment, then install Brightmoon:

```bash
python -m pip install -e ".[app]"
```

Install the upstream TRIBE v2 source package so Brightmoon can use its `FmriEncoder` architecture:

```bash
python -m pip install "git+https://github.com/facebookresearch/tribev2.git"
```

Install FFmpeg separately and make sure `ffmpeg` is on `PATH`. The first run downloads TRIBE and feature-model weights into the Hugging Face cache. Access to gated model repositories may require Hugging Face authentication and acceptance of their terms.

For NVIDIA GPU text inference, install the optional quantization dependency if your platform supports it:

```bash
python -m pip install -e ".[app,cuda-quantization]"
```

## Run a prediction

```bash
brightmoon predict --text passage.txt --out runs/passage
brightmoon predict --audio speech.wav --out runs/speech
brightmoon predict --video clip.mp4 --out runs/clip
brightmoon intervals runs/clip --regions L_PGi R_AVI --window-seconds 8
brightmoon compare runs/a runs/b --regions L_PGi R_AVI
```

Multiple inputs can be supplied in one run:

```bash
brightmoon predict \
  --text transcript.txt \
  --audio speech.wav \
  --video clip.mp4 \
  --out runs/combined
```

Choose `--device auto`, `--device cpu`, or `--device cuda`. Text timing defaults to an estimated 250 words per minute and can be changed with `--wpm`.

## Open the viewer

```bash
brightmoon app
```

The viewer accepts text, audio, and video files, runs a prediction, and shows the selected time alongside media, region traces, and a cortical surface view. You can also open a completed run from its output directory.

For larger video batches, try `--video-batch-size 2` or `4`. Higher values use more GPU memory; the default is `1`.

## Outputs

Each run directory contains:

- `regions.parquet`: time-indexed region values and aligned text context.
- `vertices.npy`: per-time-point cortical vertex predictions.
- `latents.npy`: captured predictor features, when available.
- `metadata.json`: model, input modality, timing, and run settings.

## Limits and licensing

Brightmoon exposes model outputs and user-selected calculations. It does not define what a region or value means for a particular use. Text timing is estimated from the selected words-per-minute rate.

Brightmoon does not include TRIBE v2 source or weights. TRIBE code, checkpoint, and feature models retain their own licenses and access requirements. Review those terms before use or redistribution.
