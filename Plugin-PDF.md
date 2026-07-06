# PDF Translation

The **PDF** plugin translates PDFs while keeping their layout — columns, fonts, figures and positioning — using the **BabelDOC** engine.

Install it from the [Plugins](Plugins-Overview) page (then restart).

## Translate a PDF

1. Add the PDF on the [File Translation](File-Translation) page.
2. When a PDF is selected, a **PDF options** group appears.
3. Pick your target language and **Start Translation**.

## PDF options

All default to off:

| Option | Effect |
|---|---|
| Translate tables | Also translate text inside tables |
| OCR scanned pages | Run OCR on pages that have no text layer |
| Dual / alternating | Produce an alternating original/translation layout |
| Pages | Limit to a page range |
| Only translated pages | Output just the pages that were translated |

## Scanned PDFs

A PDF with **no text layer** (a scan or image-only export) can't be handled by BabelDOC. LinguaHaru automatically routes it to [Manga Mode](Plugin-Manga) (GPU OCR), which rasterizes pages, detects text, and draws the translation back in — so scanned documents still translate.

## Tips

* For a bilingual PDF, use the **dual / alternating** option or the general [bilingual](Translation-Options) setting.
* Very large PDFs are batched and **[resumable](History-and-Resume)**.
* The packaged build bundles everything needed; from source, install `plugins/pdf/requirements.txt`.
