# Supported Formats

LinguaHaru translates the **content** of a file while preserving its structure — layout, tables, images, styles and timing. Some formats need an optional [plugin](Plugins-Overview) (installed on demand from inside the app).

| Category | Formats | Plugin |
|---|---|---|
| Office documents | DOCX · PPTX · XLSX | Built-in |
| PDF | PDF (layout-preserving) | [PDF](Plugin-PDF) |
| Text & e-books | TXT · Markdown · HTML · EPUB · ODT · JSON · CSV / TSV | Built-in |
| Subtitles | SRT · VTT · ASS · SSA · LRC | Built-in |
| Images | PNG · JPG · WebP · BMP … including scanned manga | [Image OCR](Plugin-Image-OCR) / [Manga](Plugin-Manga) |
| Video & audio | MP4 · MKV · MP3 · WAV … auto-transcribe + translate subtitles | [Video/Audio](Plugin-Video-Audio) |
| Live speech | Microphone or system audio, translated as you speak | [Real-Time Voice](Real-Time-Voice) |

## What "preserved" means

* **Office / PDF** — headings, tables (including merged cells and nested tables), inserted images and charts, colors and page breaks stay in place; only the text is translated.
* **Subtitles** — timing and styling are untouched; you can also output **bilingual** subtitles (original + translation).
* **Images / Manga** — text is detected, erased, and the translation is drawn back in the original position (vertical typesetting supported for manga).
* **Video / Audio** — speech is transcribed to subtitles, then translated; you get a subtitle file (and optional bilingual subtitles).

## Notes

* Bilingual output is available for Word, Excel, PDF, subtitles, TXT, MD, EPUB and HTML — see [Translation Options](Translation-Options).
* Scanned PDFs with no text layer are automatically routed to [Manga Mode](Plugin-Manga) (GPU OCR) instead of BabelDOC.
* Large files are processed in smart batches with retries and are fully **[resumable](History-and-Resume)** if interrupted.
