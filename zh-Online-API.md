# 在线 API

在线接口调用云端 LLM。这是推荐的方式——质量与速度最佳，且通常成本极低。

## 推荐：DeepSeek

**[DeepSeek](https://platform.deepseek.com/)** 快速、高质量且价格低廉。

1. 在 DeepSeek 平台注册账号并生成一个 API 密钥。
2. 在[接口管理](zh-Interface-Management)中添加 DeepSeek 接口（或使用模板）：
   * Base URL：`https://api.deepseek.com/v1`
   * Model ID：`deepseek-chat`
   * API Key：你的密钥
3. 点击卡片将其启用。

## 任何兼容 OpenAI 的服务商

LinguaHaru 可与任何兼容 OpenAI 的对话端点配合使用。只需在[接口管理](zh-Interface-Management)中设置 **Base URL**、**Model ID** 和 **API Key** 即可。例如 OpenAI，以及各种提供 OpenAI 风格 API 的聚合器/代理服务。

## 限流与线程

* 将 **RPM Limit** 设为你的服务商每分钟请求数上限，让 LinguaHaru 自行控制节奏，避免触发限流错误。
* **Thread Count** 控制并行运行的请求数量。线程越多，在允许的服务商上速度越快；如果触发了限制，就调低它。

## 成本与 token

仪表盘会显示服务商为每次运行报告的精确 **token 用量**。价格因服务商和模型而异——请查看你的服务商页面了解当前费率。

## 对中国网络友好

依赖、模型和更新的下载会自动回退到快速镜像（清华 PyPI、hf-mirror、ModelScope、百度 BOS、ghproxy），因此在中国大陆网络下也能顺利完成配置。

更倾向完全离线？请参阅[本地模型](zh-Local-Models)。
