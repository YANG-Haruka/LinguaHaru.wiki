# ⚙️ Custom API Integration Guide | LinguaHaru

LinguaHaru supports custom third-party APIs compatible with OpenAI's API format (e.g., Grok, DeepSeek, OpenRouter).  
This guide explains how to configure and use them.

---

## ✅ Basic JSON Configuration

Create a `.json` file in the following format:

```json
{
    "base_url": "https://api.openai.com/v1",
    "model": "gpt-4o",
    "top_p": 0.95,
    "temperature": 0.75,
    "presence_penalty": 0.0,
    "frequency_penalty": 0.0
}
```

### 📌 Field Descriptions

- `base_url` (required): The base endpoint of the API, must end with `/v1`  
  Examples:
  - `https://api.openai.com/v1`
  - `https://api.deepseek.com/v1`
  - `https://api.openrouter.ai/v1`
  - `https://api.x.ai/v1`

- `model` (required): The model name supported by the provider (e.g., `gpt-4o`, `grok-3`)

- Optional OpenAI-style parameters:
  - `top_p`: Sampling diversity
  - `temperature`: Response randomness
  - `presence_penalty` / `frequency_penalty`: Repetition penalties

---

## 🔧 Example: Grok API Setup

### Steps

1. Visit [Grok Docs](https://x.ai)
2. Get the required details:
   - `base_url`: `https://api.x.ai/v1`
   - `model`: `grok-3`

3. Create a file `Grok3.json` with:

```json
{
    "base_url": "https://api.x.ai/v1",
    "model": "grok-3"
}
```

4. Rename it to:

```
(Grok) Grok3.json
```

Or copy from `Custom.json` and rename it (do **not** name it `Custom.json`).

---

## 🚀 How to Use in LinguaHaru

1. Place `.json` file in:

```
LinguaHaru/config/api_config
```

2. Launch LinguaHaru, switch to Online Mode
3. Select model: `(Grok) Grok3`
4. Enter your API key and start translating

---

## ⚠️ Notes

- `base_url` must end with `/v1`, do not include `/chat/completions`
- `model` name must match your provider
- File name should follow `(Provider) ModelName.json` format
