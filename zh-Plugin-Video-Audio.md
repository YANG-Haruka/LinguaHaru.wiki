# 视频与音频

**视频/音频**插件将视频或音频文件中的语音转录为字幕，然后进行翻译——因此你可以为任意片段得到一份字幕文件（可选**双语**）。ffmpeg 已内置（通过 imageio-ffmpeg 提供），无需在 PATH 中安装。

从[插件](zh-Plugins-Overview)页面安装（然后重启）。

## 翻译视频或音频文件

1. 在[文件翻译](zh-File-Translation)页面添加一个 MP4、MKV、MP3、WAV……
2. 选择目标语言。
3. 可选地切换**翻译字幕**（关闭 = 仅转录，不翻译）。
4. 点击**开始翻译**——你会得到一份包含译文（或双语）行的字幕文件。

## 语音转文字模型

在[模型管理](zh-Model-Management)中选择 STT 模型：

* **SenseVoice Small** — 默认；速度快，覆盖中文/英文/日文/韩文/粤语。
* **Faster-Whisper** — tiny / base / small / large-v3-turbo；支持更多语言，但体积更大、速度更慢。
* 还提供 **Qwen3-ASR** 以及一款针对动漫调优的 Whisper。

模型首次使用时会自动下载。在受支持的 NVIDIA GPU 上，转录会在 GPU 上运行。

## 双语字幕

启用[双语输出](zh-Translation-Options)，即可让每条字幕堆叠显示原文 + 译文——非常适合语言学习或双语发布。

## 相关

* 对于**实时**语音（而非文件），请使用[实时语音](zh-Real-Time-Voice)。
* 字幕文件本身（SRT/VTT/ASS/SSA/LRC）由内置引擎翻译，无需此插件。
