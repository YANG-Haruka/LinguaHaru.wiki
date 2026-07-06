# Plugins Overview

Heavy features are **plugins** — the base app stays small, and you install only what you need, from inside the app. GPU acceleration is set up automatically.

<div align="center"><img src="img/screenshots/plugins.png" width="90%" alt="Plugins"/></div>

## The plugins

| Plugin | Adds | GPU |
|---|---|---|
| [PDF](Plugin-PDF) | Layout-preserving PDF translation (BabelDOC) | — |
| [Image OCR](Plugin-Image-OCR) | Translate text inside images; PP-OCRv6 | Auto (~60× faster) |
| [Manga Mode](Plugin-Manga) | Scanned comics/PDF: bubble detection, erase, re-typeset | Auto |
| [Video / Audio](Plugin-Video-Audio) | Speech-to-text + subtitle translation; bundled ffmpeg | Auto |
| [Real-Time Voice](Real-Time-Voice) | Streaming live captions | Auto |
| Voice input | Microphone input + read-aloud on the Quick Translate page | Auto |

## Install and manage

1. Open the **Plugins** page.
2. Click **Install** on a plugin. Its default model downloads automatically afterward.
3. **Restart** the app after installing so the new file types are recognized.
4. To remove it, click **Uninstall** — the plugin's dependencies are fully cleaned up.

## Automatic GPU

If an NVIDIA GPU is present but your PyTorch/onnxruntime is CPU-only, LinguaHaru installs the matching **CUDA** runtime automatically when you install a GPU-capable plugin — no manual CUDA setup. On a supported GPU, image OCR runs roughly 60× faster.

## Models

Each plugin manages its own models (install / delete / switch) from its card and from **Settings → Model Management**. See [Model Management](Model-Management). All models live under a single, relocatable `data/models` folder.
