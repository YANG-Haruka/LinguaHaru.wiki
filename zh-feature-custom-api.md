# ⚙️ 自定义 API 接口指南｜LinguaHaru

LinguaHaru 支持接入符合 OpenAI API 协议格式的第三方自定义接口（如 Grok、DeepSeek、OpenRouter 等）。  
本页面将介绍配置格式、使用方法和注意事项。

---

## ✅ 基本配置格式（JSON）

创建一个 `.json` 文件，格式如下：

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

### 📌 字段说明

- `base_url`（必填）：API 接口的基础地址，必须以 `/v1` 结尾  
  例如：
  - `https://api.openai.com/v1`
  - `https://api.deepseek.com/v1`
  - `https://api.openrouter.ai/v1`
  - `https://api.x.ai/v1`

- `model`（必填）：对应服务所支持的模型名称，如 `gpt-4o`、`grok-3`

- 其余参数为 OpenAI Chat API 支持的可选参数，可视情况调整：
  - `top_p`：控制多样性，默认 `0.95`
  - `temperature`：温度值，控制随机性
  - `presence_penalty` / `frequency_penalty`：惩罚项，控制重复度

---

## 🔧 示例：接入 Grok API

### 步骤

1. 打开 [Grok 官方文档](https://x.ai)
2. 查找接口参数，确认如下信息：
   - `base_url`：`https://api.x.ai/v1`
   - `model`：`grok-3`

3. 创建文件 `Grok3.json`，内容如下：

```json
{
    "base_url": "https://api.x.ai/v1",
    "model": "grok-3"
}
```

4. 将文件重命名为带括号的格式，如：

```
（Grok）Grok3.json
```

或直接编辑 `LinguaHaru/configs/Custom.json` 并重命名（**文件名不能为 Custom**）。

---

## 🚀 使用方法

1. 将 `.json` 文件放入：

```
LinguaHaru/config/api_config
```

2. 启动 LinguaHaru，切换至【在线模式】
3. 在模型下拉框中选择「（Grok）Grok3」
4. 填写您的 API 密钥，即可使用

---

## ⚠️ 注意事项

- `base_url` 必须符合 OpenAI 协议格式，结尾为 `/v1`，不应带 `/chat/completions`
- `model` 名称必须与平台要求一致
- 文件名建议使用括号+平台名称命名，例如：
  - `（DeepSeek）Flash.json`
  - `（OpenRouter）Claude3.json`
