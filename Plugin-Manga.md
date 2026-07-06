# Manga Mode

**Manga Mode** translates scanned comics and manga — as images or PDFs — by detecting speech bubbles, grouping the text, erasing the original, and drawing the translation back in, with vertical typesetting where appropriate. It can output **PDF → PDF**.

It's part of the [Image OCR](Plugin-Image-OCR) plugin family; install from [Plugins](Plugins-Overview) (then restart).

## What it does

1. Rasterizes each page.
2. Detects text regions and **groups them into bubbles**.
3. Recognizes the text (GPU OCR) and translates it.
4. **Erases** the original text and **re-types** the translation in the bubble, using vertical layout for CJK where it fits.
5. Repacks the result (image, or PDF → PDF for multi-page input).

## Use it

1. Add a manga image, or a scanned/comic **PDF**, on [File Translation](File-Translation).
2. A PDF with no text layer is auto-routed here; you can also enable manga handling explicitly.
3. Pick the target language and **Start Translation**.
4. Review and, if needed, touch up in [Proofread](Proofread) before the final export.

## Notes

* Built in-house (no new proprietary model), reusing the [Image OCR](Plugin-Image-OCR) pipeline for recognition.
* GPU accelerates detection and OCR automatically.
* Best results come from clean, higher-resolution scans.

See the before/after manga example on the [home page](en-Home).
