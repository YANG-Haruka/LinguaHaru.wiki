# File Translation

The **File Translation** page translates whole documents, subtitles and media while preserving their structure. See [Supported Formats](Supported-Formats) for the full list.

<div align="center"><img src="img/screenshots/translate-done.png" width="90%" alt="File Translation dashboard"/></div>

## Translate a file

1. Open **File Translation**.
2. Drag files onto the drop zone (or click to browse). You can queue several at once.
3. Pick the **source** (or Auto Detect) and **target** language.
4. Set any [Translation Options](Translation-Options) (bilingual, mode, etc.) if you want.
5. Click **Start Translation** and watch the live dashboard.
6. At 100%, click **Download result** (a single file, or a zip for a batch).

## The live dashboard

While running, the dashboard shows progress, files done, elapsed time, speed, token usage, thread count, and CPU/GPU usage. It counts **items**, not batches, so it reaches a true 100%.

## Pause, resume, stop, take over

* **Pause** blocks in place — the process, models and progress stay alive; **Resume** continues from the exact point.
* **Stop** ends the run; the partial result and state are saved so you can continue later from [History](History-and-Resume).
* You can start a run from the form and later **take over** its live dashboard from another view.

## Reliability

* Results are written atomically and flushed continuously, so a crash or running out of credits never corrupts the output and the job is **[resumable](History-and-Resume)**.
* Retries use exponential backoff; a post-translation QA pass flags anything suspicious.
* Fatal API errors (bad key, no balance) stop cleanly with a localized explanation, and the run goes to History for a one-click resume after you fix it.

## Related

* [Glossary](Glossary) — force your terminology across the document.
* [Proofread](Proofread) — review the finished translation and re-export.
* [Translation Options](Translation-Options) — bilingual output, tone, length, placeholder protection.
