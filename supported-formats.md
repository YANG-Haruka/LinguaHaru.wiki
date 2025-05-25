# 📄 Supported File Formats | LinguaHaru

LinguaHaru supports a variety of mainstream file types for translation. Some formats may have limitations depending on their structure and content.

## 📝 Word (.docx)

- ✅ Supports regular paragraphs and standard formatting
- ⚠️ Table of Contents (TOC) is not supported
- ⚠️ If a paragraph contains both **bold** and **regular** text, it will adopt the **format of the first character**  
  Example: `【I】 am fine` → becomes `【I am fine】` (entirely bold)

## 📊 Excel (.xlsx)

- ✅ Supports translatable text in spreadsheet cells
- 📘 Two modes are available, see: [Excel Mode 2 (Excel only)](feature-excel2-word.md)

## 📑 PowerPoint (.pptx)

- ✅ Translates text inside text boxes
- ⚠️ Bold/regular mixed lines adopt the first word's format (same behavior as Word)

## 📰 PDF (.pdf)

- ⚠️ Table content not yet supported
- ⚠️ Only supports OCR-processed text PDFs
- ❌ Scanned images or photo-based PDFs are not supported
- ⚠️ Font overlap may occur after translation in some cases. Re-translation or cleaner input is recommended

## 📘 Markdown (.md)

- ✅ Fully supported with structure retained

## 📝 Plain Text (.txt)

- ✅ Full support with all encodings
- ✅ Highly stable and compatible

## 🎬 Subtitle Files (.srt)

- ✅ Fully supported with timecode structure preserved
- ✅ Ideal for video subtitle translation

## 📬 Notes

For issues or unsupported formats, please report via GitHub Issue or email. We continuously improve compatibility and accuracy.
