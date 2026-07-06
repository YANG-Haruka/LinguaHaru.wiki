# Local Models

Run translation entirely on your own machine — no cloud, no API key, full privacy. LinguaHaru talks to local model servers that expose an OpenAI-compatible API: **Ollama** and **LM Studio**.

<div align="center"><img src="img/ollama.png" width="60%" alt="Ollama"/></div>

## Ollama

1. Install [Ollama](https://ollama.com/) and pull a model, e.g.:
   ```bash
   ollama pull qwen2.5:7b
   ```
2. Ollama serves an OpenAI-compatible endpoint at `http://localhost:11434/v1`.
3. In [Interface Management](Interface-Management), add an interface:
   * Base URL: `http://localhost:11434/v1`
   * Model ID: the model you pulled (e.g. `qwen2.5:7b`)
   * API Key: anything (not checked locally)
4. Activate the card.

## LM Studio

1. Install [LM Studio](https://lmstudio.ai/), download a model, and start its **local server**.
2. It exposes an OpenAI-compatible endpoint (default `http://localhost:1234/v1`).
3. Add an interface in [Interface Management](Interface-Management) pointing at that URL and the loaded model's ID, then activate.

## Performance notes

* LinguaHaru batches to each model's **real loaded context window** (not the theoretical max), so throughput adapts to your setup.
* A **larger context window** means fewer round-trips and faster document translation — prefer models/configs with a big context.
* **Reasoning models** burn many extra tokens "thinking" and are usually slower for bulk translation; a straightforward instruct model is often the better choice.
* Quality and speed of local models vary a lot by hardware. In many cases a cloud API ([Online API](Online-API)) is clearly faster and better — use local models when offline or privacy is the priority.
