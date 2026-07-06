# Online API

Online interfaces call a cloud LLM. This is the recommended setup — the best quality and speed, usually for a very low cost.

## Recommended: DeepSeek

**[DeepSeek](https://platform.deepseek.com/)** is fast, high quality and inexpensive.

1. Create an account at the DeepSeek platform and generate an API key.
2. In [Interface Management](Interface-Management), add the DeepSeek interface (or use the template):
   * Base URL: `https://api.deepseek.com/v1`
   * Model ID: `deepseek-chat`
   * API Key: your key
3. Click the card to activate it.

## Any OpenAI-compatible provider

LinguaHaru works with any OpenAI-compatible chat endpoint. Just set the **Base URL**, **Model ID** and **API Key** in [Interface Management](Interface-Management). Examples include OpenAI, and various aggregators/proxies that expose an OpenAI-style API.

## Rate limits and threads

* Set **RPM Limit** to your provider's requests-per-minute cap so LinguaHaru paces itself and avoids rate-limit errors.
* **Thread Count** controls how many requests run in parallel. More threads = faster on providers that allow it; lower it if you hit limits.

## Cost and tokens

The dashboard shows the exact **token usage** reported by the provider for each run. Pricing varies by provider and model — check your provider's page for current rates.

## China-network friendly

Dependency, model and update downloads automatically fall back to fast mirrors (Tsinghua PyPI, hf-mirror, ModelScope, Baidu BOS, ghproxy), so setup works smoothly on mainland networks.

Prefer to stay fully offline? See [Local Models](Local-Models).
