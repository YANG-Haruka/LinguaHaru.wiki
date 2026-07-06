# Custom Language

LinguaHaru ships with a set of source/target languages and a fully localized UI in 13 languages. If you need a language the pickers don't list, you can add it.

## Add a translation language

The source/target language list is driven by the app's language configuration. To add one:

1. Add the language (its display name and code) to the language config used by the backend (`config/locales` / `core/languages_config.py` in a source install).
2. Restart the app — it appears in the source/target pickers.
3. Make sure your chosen model actually supports that language; the translation prompt is built from the language you select.

For a one-off, you can also translate **into** a listed language and note that the model will follow the target you pick.

## Prompts

Translation prompts are per target language (kept as prompt files). If you add a new target language and want the best quality, you can provide a matching prompt so the model gets clear instructions for it; otherwise a general prompt is used.

## UI language

The **interface** language (menus, labels) is separate from the translation languages. Pick it from the bottom-left **Interface Language** selector. UI translations live in `config/locales/<lang>.json`; the English file is the source of truth and gaps are auto-backfilled.

## Glossary across languages

A [glossary](Glossary) can include a column for your custom language (header = its code), so your terminology is enforced for it too.
