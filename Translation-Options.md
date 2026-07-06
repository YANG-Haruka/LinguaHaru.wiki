# Translation Options

These options shape *how* a translation is produced. Set them before starting a run (in **Settings** and on the translate page). Sensible defaults mean you can ignore them entirely if you like.

## Bilingual output

Output the **translation alongside the original** instead of replacing it — the translation is placed next to or above each source segment.

* Available for **Word, Excel, PDF, subtitles, TXT, Markdown, EPUB and HTML**.
* Options include **bold** the translation and a **color** for the translated text.
* For subtitles, bilingual gives you original + translation stacked per cue.

## Translation mode

A mode is a preset of sampling parameters tuned for a purpose:

| Mode | Best for |
|---|---|
| Standard | General documents (balanced) |
| Precise | Technical / literal text (low temperature, stable) |
| Natural | Fluent, reader-friendly prose |
| Polish | An extra refinement pass for the smoothest output |
| Subtitle | Concise lines that fit on screen |

## Tone and length

* **Tone** — keep the source tone, or steer toward **formal** or **casual**.
* **Length** — keep close to the original length, allow it to expand, or push for **concise** output (useful for subtitles and UI strings).

## Placeholder protection

Code-like tokens — `%s`, `${var}`, `{count}`, ICU placeholders — are **masked** before translation and restored after, so the model can't accidentally translate or drop them. On by default; important for software strings and templated text.

## Context de-duplication

An optional optimization that avoids re-sending repeated context, reducing tokens on highly repetitive files. Off by default.

## Where to set them

* Document runs: the **Translation Options** and **Advanced Options** cards in **Settings**, plus the options shown on the translate page (e.g. **PDF options** appear when a PDF is selected).
* Real-time voice and quick translate use the same engine and glossary.
