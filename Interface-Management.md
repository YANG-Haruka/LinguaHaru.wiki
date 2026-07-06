# Interface Management

An **interface** is a translation provider (a model + endpoint + key). The **Interface Management** page is where you add, configure and activate them. The active interface is what every translation uses.

## Add and activate

1. Open **Interface Management**.
2. Click **Add Interface** (or pick a built-in template such as DeepSeek).
3. Fill in the fields (see below) and save.
4. **Single-click** a card to make it the active interface. **Double-click** to edit its settings.

## Fields

| Field | Meaning |
|---|---|
| Base URL | The API endpoint, e.g. `https://api.deepseek.com/v1` |
| Model ID | The model name, e.g. `deepseek-chat` |
| API Key | Your provider key (stored locally; leave blank when editing to keep the current one) |
| Temperature / Top P | Sampling controls — leave default unless you know you need them |
| RPM Limit | Requests-per-minute cap (`0` = no limit). Protects you from rate-limit errors |
| Thread Count | Parallel requests for this model (blank = a sensible default) |

Keys are stored locally on your machine and never leave it except to call the provider you configured.

## Online vs local

* **Online** interfaces call a cloud API — see [Online API](Online-API). This is the recommended path (fast, high quality, cheap with DeepSeek).
* **Local** interfaces call a model running on your own machine via [Ollama or LM Studio](Local-Models) — fully offline.

## Tips

* You can keep several interfaces and switch with a click (e.g. a fast cheap model for drafts, a stronger one for final passes).
* Fatal key/quota errors (invalid key, insufficient balance) are detected and explained in your language, and the run is saved to [History](History-and-Resume) so you can resume after fixing it.
* Free ways to start are covered in [Free API Options](Free-API).
