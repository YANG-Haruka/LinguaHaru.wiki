# History & Resume

Every translation you run is recorded, and interrupted or failed runs can be continued with one click.

<div align="center"><img src="img/screenshots/history.png" width="90%" alt="History"/></div>

## History

The **History** page lists each finished (or stopped/failed) translation as a row with its file type, languages, model, status, time, token usage and output path. You can:

* **Filter** by file type and **sort** by time, type or name.
* Open a row for details, download the result again, or delete the record.

History is stored in a local database and is per-user (isolated per browser session on the web).

## Resume / Continue

If a run was **stopped**, **failed** (e.g. ran out of credits) or **interrupted**, its partial progress and settings are saved. From the record's detail menu, choose **Continue Translation**:

* It reuses the exact same languages, model, glossary, bilingual settings and working folders.
* Already-translated segments are kept; only the remaining ones are translated.
* This makes even very large jobs safe to interrupt and pick up later.

## Why it's reliable

* The result file is written atomically and flushed continuously, so a crash or power loss never corrupts it and progress is always recoverable.
* **Pause ≠ Stop:** pause holds in place and resumes from the exact point; stop ends the run but still saves state for a later Continue.

## Related

* [File Translation](File-Translation) — pause / resume / stop controls during a run.
* [Interface Management](Interface-Management) — fix a key/quota problem, then Continue from History.
