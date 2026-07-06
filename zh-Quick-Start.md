# 快速开始

几分钟内从下载走到你的第一次翻译。

## 方式 A（推荐）：便携版

无需 Python，无需配置 CUDA。下载、解压、双击即可。

1. 从 [Releases](https://github.com/YANG-Haruka/LinguaHaru/releases/latest) 下载：
   * `LinguaHaru-*-desktop-portable.zip` — 原生桌面应用
   * `LinguaHaru-*-web-portable.zip` — 网页版（在浏览器中打开）
2. 解压到任意位置，运行 **`Start-Desktop.bat`** 或 **`Start-Web.bat`**。
3. 打开 **[接口管理](zh-Interface-Management)**，添加一个接口（例如 DeepSeek），粘贴你的 API 密钥，然后点击卡片将其启用。
4. 需要 PDF / OCR / 视频 / 实时语音？在 **[插件](zh-Plugins-Overview)** 页面安装它们——GPU 会自动处理。

## 方式 B：从源码运行

```bash
conda create -n lingua-haru python=3.12 && conda activate lingua-haru
pip install -r requirements/base.txt

pip install -r requirements/web.txt   # Web:     python -m webapp.server
pip install -r requirements/qt.txt    # Desktop: python app_qt.py
```

可选插件可以在应用内安装，也可以手动安装：

```bash
pip install -r plugins/pdf/requirements.txt       # PDF (BabelDOC)
pip install -r plugins/ocr/requirements.txt       # Image OCR + Manga Mode
pip install -r plugins/video/requirements.txt     # Video/Audio + Real-Time Voice
pip install -r plugins/speechio/requirements.txt  # Voice input + read-aloud
```

## 你的第一次翻译

1. 进入 **Translate**（快速文本）或 **File Translation**（文档）。
2. 翻译文件时：把文件拖进来，选择目标语言，然后点击 **Start Translation**。
3. 观察实时仪表盘；进度到达 100% 时，点击 **Download result**。

中途被打断，或想在运行途中修改设置？请参阅 **[历史与续传](zh-History-and-Resume)** 和 **[翻译选项](zh-Translation-Options)**。

## 推荐引擎

**[DeepSeek](https://platform.deepseek.com/)** — 快速、高质量且价格低廉。在[接口管理](zh-Interface-Management)中粘贴你的密钥并启用。更倾向离线使用？请参阅[本地模型](zh-Local-Models)。
