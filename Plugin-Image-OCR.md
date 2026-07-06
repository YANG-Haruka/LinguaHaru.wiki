# Image OCR

The **Image OCR** plugin translates the text *inside* images — signs, screenshots, posters, labels — detecting the text, erasing it, and drawing the translation back in place.

Install it from the [Plugins](Plugins-Overview) page (then restart).

## Translate an image

1. Add an image (PNG, JPG, WebP, BMP…) on [File Translation](File-Translation).
2. Choose the target language and **Start Translation**.
3. Download the translated image with the new text rendered in position.

## Engines and languages

* Uses **PaddleOCR PP-OCRv6** (with a no-Paddle **RapidOCR/ONNX** fallback in the packaged build).
* The recognition model is chosen automatically from the source language:
  * Japanese → Japanese model, Korean → Korean, Russian → Cyrillic, Latin languages → Latin group, Chinese/English/Thai/Auto → CH+EN.
* Model size is configurable in [Model Management](Model-Management).

## GPU

With an NVIDIA GPU, LinguaHaru installs the CUDA onnxruntime automatically so OCR runs roughly **60× faster** than CPU. No manual setup.

## Manga and comics

For scanned comics and manga, use **[Manga Mode](Plugin-Manga)** instead — it adds speech-bubble grouping and vertical typesetting on top of OCR, and can output PDF→PDF.

## Tips

* Higher-resolution source images give better detection and cleaner re-typesetting.
* Set the correct source language for the best recognition model (or leave Auto for CH+EN).
