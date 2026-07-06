# 插件总览

重量级功能都以**插件**形式提供——基础程序保持轻量，你只需在应用内安装真正需要的部分。GPU 加速会自动配置。

<div align="center"><img src="img/screenshots/plugins.png" width="90%" alt="Plugins"/></div>

## 各个插件

| 插件 | 提供功能 | GPU |
|---|---|---|
| [PDF](zh-Plugin-PDF) | 保留版式的 PDF 翻译（BabelDOC） | — |
| [图像 OCR](zh-Plugin-Image-OCR) | 翻译图像内的文字；PP-OCRv6 | 自动（约快 60 倍） |
| [漫画模式](zh-Plugin-Manga) | 扫描版漫画/PDF：气泡检测、擦除、重新排版 | 自动 |
| [视频 / 音频](zh-Plugin-Video-Audio) | 语音转文字 + 字幕翻译；内置 ffmpeg | 自动 |
| [实时语音](zh-Real-Time-Voice) | 流式实时字幕 | 自动 |
| 语音输入 | 在快速翻译页面进行麦克风输入 + 朗读 | 自动 |

## 安装与管理

1. 打开**插件**页面。
2. 在某个插件上点击**安装**，随后会自动下载其默认模型。
3. 安装后**重启**应用，让新的文件类型被识别。
4. 若要移除，点击**卸载**——该插件的依赖会被彻底清理。

## 自动 GPU

如果系统中存在 NVIDIA GPU，但你的 PyTorch/onnxruntime 是仅 CPU 版本，那么当你安装一个支持 GPU 的插件时，LinguaHaru 会自动安装匹配的 **CUDA** 运行时——无需手动配置 CUDA。在受支持的 GPU 上，图像 OCR 的运行速度大约快 60 倍。

## 模型

每个插件都在自己的卡片以及**设置 → 模型管理**中管理各自的模型（安装 / 删除 / 切换）。参见[模型管理](zh-Model-Management)。所有模型都集中存放在一个可迁移的 `data/models` 文件夹下。
