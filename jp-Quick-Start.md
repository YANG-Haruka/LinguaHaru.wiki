# クイックスタート

ダウンロードから最初の翻訳まで、数分で完了します。

## 方法 A（推奨）: ポータブルビルド

Python も CUDA のセットアップも不要です。ダウンロードして解凍し、ダブルクリックするだけです。

1. [Releases](https://github.com/YANG-Haruka/LinguaHaru/releases/latest) からダウンロードします:
   * `LinguaHaru-*-desktop-portable.zip` — ネイティブのデスクトップアプリ
   * `LinguaHaru-*-web-portable.zip` — Web 版（ブラウザで開きます）
2. 任意の場所に解凍し、**`Start-Desktop.bat`** または **`Start-Web.bat`** を実行します。
3. **[インターフェース管理](jp-Interface-Management)** を開き、インターフェース（例: DeepSeek）を追加して、API キーを貼り付け、カードをクリックして有効化します。
4. PDF / OCR / 動画 / リアルタイム音声が必要ですか？ **[プラグイン](jp-Plugins-Overview)** ページからインストールできます。GPU は自動的に処理されます。

## 方法 B: ソースから実行

```bash
conda create -n lingua-haru python=3.12 && conda activate lingua-haru
pip install -r requirements/base.txt

pip install -r requirements/web.txt   # Web:     python -m webapp.server
pip install -r requirements/qt.txt    # Desktop: python app_qt.py
```

オプションのプラグインは、アプリ内からインストールするか、手動でインストールできます:

```bash
pip install -r plugins/pdf/requirements.txt       # PDF (BabelDOC)
pip install -r plugins/ocr/requirements.txt       # Image OCR + Manga Mode
pip install -r plugins/video/requirements.txt     # Video/Audio + Real-Time Voice
pip install -r plugins/speechio/requirements.txt  # Voice input + read-aloud
```

## はじめての翻訳

1. **Translate**（クイックテキスト）または **File Translation**（ドキュメント）を開きます。
2. ファイルの場合: ドラッグ＆ドロップし、ターゲット言語を選んで、**Start Translation** をクリックします。
3. ライブダッシュボードを見守り、100% に達したら **Download result** をクリックします。

途中で中断したり、実行中に変更したくなったりした場合は、**[履歴と再開](jp-History-and-Resume)** と **[翻訳オプション](jp-Translation-Options)** をご覧ください。

## おすすめのエンジン

**[DeepSeek](https://platform.deepseek.com/)** — 高速で高品質、しかも低価格です。[インターフェース管理](jp-Interface-Management) でキーを貼り付けて有効化してください。オフラインがよいですか？ [ローカルモデル](jp-Local-Models) をご覧ください。
