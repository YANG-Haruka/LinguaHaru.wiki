# 本地模型

完全在你自己的机器上运行翻译——无云端、无 API 密钥、完全隐私。LinguaHaru 与提供兼容 OpenAI API 的本地模型服务器通信：**Ollama** 和 **LM Studio**。

<div align="center"><img src="img/ollama.png" width="60%" alt="Ollama"/></div>

## Ollama

1. 安装 [Ollama](https://ollama.com/) 并拉取一个模型，例如：
   ```bash
   ollama pull qwen2.5:7b
   ```
2. Ollama 会在 `http://localhost:11434/v1` 提供一个兼容 OpenAI 的端点。
3. 在[接口管理](zh-Interface-Management)中添加一个接口：
   * Base URL：`http://localhost:11434/v1`
   * Model ID：你拉取的模型（例如 `qwen2.5:7b`）
   * API Key：随便填（本地不做校验）
4. 启用该卡片。

## LM Studio

1. 安装 [LM Studio](https://lmstudio.ai/)，下载一个模型，并启动它的**本地服务器**。
2. 它会提供一个兼容 OpenAI 的端点（默认 `http://localhost:1234/v1`）。
3. 在[接口管理](zh-Interface-Management)中添加一个指向该 URL 及已加载模型 ID 的接口，然后启用。

## 性能说明

* LinguaHaru 会按每个模型的**实际已加载上下文窗口**（而非理论最大值）来分批，因此吞吐量会自适应你的配置。
* **更大的上下文窗口**意味着更少的往返次数和更快的文档翻译——优先选择上下文较大的模型/配置。
* **推理模型**会在“思考”上烧掉大量额外 token，用于批量翻译通常更慢；一个直截了当的 instruct 模型往往是更好的选择。
* 本地模型的质量与速度因硬件差异很大。在许多情况下，云端 API（[在线 API](zh-Online-API)）明显更快更好——当离线或隐私是首要考量时再使用本地模型。
