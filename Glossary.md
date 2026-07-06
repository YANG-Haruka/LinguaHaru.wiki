# Glossary

A glossary forces your own terminology — product names, character names, technical terms — to be translated consistently everywhere: file translation, quick translate, and real-time voice.

## Format

A glossary is a **CSV** file. The header row is **language codes**, one column per language; each row is one term across those languages.

```csv
en,zh,ja
LinguaHaru,LinguaHaru,LinguaHaru
Yirgacheffe,耶加雪菲,イルガチェフェ
```

> ⚠️ The header must be **language codes** (`en`, `zh`, `ja`, …) — not `source`/`target`. If the header doesn't match, the glossary is silently ignored.

During translation, LinguaHaru picks the source and target columns automatically from the languages you chose.

## Manage glossaries

On the **Glossary** page you can:

* **Create** a new glossary and add rows.
* **Import** an existing CSV.
* **Edit** rows (add/remove terms).
* **Delete** a glossary.

A seed **Default** glossary is included so you have a working example to start from. Changes are kept in sync across the desktop and web frontends.

## Use a glossary

When you start a translation, pick a glossary from the selector. Its terms are injected into the prompt and enforced in the output; the post-translation check flags any term that wasn't honored.

## Tips

* Keep terms short and unambiguous; one row per concept.
* Add both directions you care about (e.g. an `en` and a `zh` column) so it works whichever way you translate.
* Glossary terms also apply to [Real-Time Voice](Real-Time-Voice) captions.
