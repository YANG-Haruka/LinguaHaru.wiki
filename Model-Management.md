# Model Management

Some plugins use downloadable models (OCR and speech-to-text). **Settings → Model Management** — and each plugin's card — let you install, switch and delete them.

## What you can do

* **Install** a model (downloads it in the background).
* **Switch** the active model for a plugin (the new one downloads if needed).
* **Delete** a model's local files to free disk space.
* See each model's **download state** and **size**, and which is active.

## OCR models

Image OCR uses **PP-OCRv6** at a configurable size. The recognition model is auto-selected from the source language (see [Image OCR](Plugin-Image-OCR)).

## Speech-to-text models

For [Video/Audio](Plugin-Video-Audio) subtitles:

* **SenseVoice Small** (default) — fast, zh/en/ja/ko/Cantonese.
* **Faster-Whisper** — tiny/base/small/large-v3-turbo; more languages, larger/slower.
* **Qwen3-ASR** and an anime-tuned Whisper.

[Real-Time Voice](Real-Time-Voice) and the Quick-Translate voice input have their own STT model settings, separate from the video-subtitle STT.

## Where models live

All models are stored under one folder (`data/models`, relocatable via the models directory setting). You can **change the location** in Model Management; existing caches are migrated. Legacy caches from earlier installs are moved in automatically on first run.

## GPU

STT and OCR run on the GPU automatically when a supported NVIDIA GPU and CUDA runtime are present — installed for you when you add a GPU-capable plugin (see [Plugins](Plugins-Overview)).
