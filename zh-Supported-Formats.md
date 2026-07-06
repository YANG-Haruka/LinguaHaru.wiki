# 支持的格式

LinguaHaru 翻译文件的**内容**，同时保留其结构——排版、表格、图片、样式与时间轴。部分格式需要可选的[插件](zh-Plugins-Overview)（在应用内按需安装）。

| 类别 | 格式 | 插件 |
|---|---|---|
| Office 文档 | DOCX · PPTX · XLSX | 内置 |
| PDF | PDF（保留排版） | [PDF](zh-Plugin-PDF) |
| 文本与电子书 | TXT · Markdown · HTML · EPUB · ODT · JSON · CSV / TSV | 内置 |
| 字幕 | SRT · VTT · ASS · SSA · LRC | 内置 |
| 图片 | PNG · JPG · WebP · BMP …… 包括扫描版漫画 | [图片 OCR](zh-Plugin-Image-OCR) / [漫画](zh-Plugin-Manga) |
| 视频与音频 | MP4 · MKV · MP3 · WAV …… 自动转写 + 翻译字幕 | [视频/音频](zh-Plugin-Video-Audio) |
| 实时语音 | 麦克风或系统声音，边说边译 | [实时语音](zh-Real-Time-Voice) |

## “保留”意味着什么

* **Office / PDF** — 标题、表格（包括合并单元格与嵌套表格）、插入的图片与图表、颜色和分页都保持原位；只有文字被翻译。
* **字幕** — 时间轴与样式完全不变；你还可以输出**双语**字幕（原文 + 译文）。
* **图片 / 漫画** — 文字被检测、擦除，然后把译文绘制回原来的位置（漫画支持竖排排版）。
* **视频 / 音频** — 语音被转写为字幕，然后翻译；你会得到一个字幕文件（以及可选的双语字幕）。

## 说明

* Word、Excel、PDF、字幕、TXT、MD、EPUB 和 HTML 均支持双语输出——参见[翻译选项](zh-Translation-Options)。
* 没有文字层的扫描版 PDF 会自动转由[漫画模式](zh-Plugin-Manga)（GPU OCR）处理，而不是 BabelDOC。
* 大文件会以智能分批的方式处理，带有重试机制，若被中断可完全**[续传](zh-History-and-Resume)**。
