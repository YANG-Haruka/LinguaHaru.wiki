# Quick Start

Get from download to your first translation in a few minutes.

## Option A (recommended): Portable build

No Python, no CUDA setup. Download, unzip, double-click.

1. Download from [Releases](https://github.com/YANG-Haruka/LinguaHaru/releases/latest):
   * `LinguaHaru-*-desktop-portable.zip` — the native desktop app
   * `LinguaHaru-*-web-portable.zip` — the web version (opens in your browser)
2. Unzip anywhere and run **`Start-Desktop.bat`** or **`Start-Web.bat`**.
3. Open **[Interface Management](Interface-Management)**, add an interface (e.g. DeepSeek), paste your API key, and click the card to activate it.
4. Need PDF / OCR / video / real-time voice? Install them from the **[Plugins](Plugins-Overview)** page — GPU is handled automatically.

## Option B: Run from source

```bash
conda create -n lingua-haru python=3.12 && conda activate lingua-haru
pip install -r requirements/base.txt

pip install -r requirements/web.txt   # Web:     python -m webapp.server
pip install -r requirements/qt.txt    # Desktop: python app_qt.py
```

Optional plugins can be installed from inside the app, or manually:

```bash
pip install -r plugins/pdf/requirements.txt       # PDF (BabelDOC)
pip install -r plugins/ocr/requirements.txt       # Image OCR + Manga Mode
pip install -r plugins/video/requirements.txt     # Video/Audio + Real-Time Voice
pip install -r plugins/speechio/requirements.txt  # Voice input + read-aloud
```

## Your first translation

1. Go to **Translate** (quick text) or **File Translation** (documents).
2. For a file: drag it in, pick the target language, and click **Start Translation**.
3. Watch the live dashboard; when it hits 100%, click **Download result**.

Interrupted or want to change something mid-run? See **[History & Resume](History-and-Resume)** and **[Translation Options](Translation-Options)**.

## Recommended engine

**[DeepSeek](https://platform.deepseek.com/)** — fast, high quality, and inexpensive. Paste your key in [Interface Management](Interface-Management) and activate. Prefer offline? See [Local Models](Local-Models).
