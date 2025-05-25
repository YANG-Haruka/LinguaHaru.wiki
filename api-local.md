# ⚙️ Local Model Setup Guide | LinguaHaru

LinguaHaru supports running local large language models for offline translation,具备**速度快、离线可用、数据隐私安全**等优势.  
本页面将指导您如何在 Windows 系统下快速配置本地模型环境.

---

## 🖥️ 硬件要求

- **必须使用独立显卡(NVIDIA GPU)**
- **建议显存:6GB 以上**
- 可通过以下方式检查本机显存:
  1. 打开任务管理器(Ctrl + Shift + Esc)
  2. 切换至**性能**→ 选择**GPU**→ 查看"专用 GPU 内存"

---

## 🧰 安装 CUDA(可选但推荐)

为了确保某些模型能高效运行,建议安装 NVIDIA 官方提供的 CUDA 工具包:

1. 访问 [CUDA 官网](https://developer.nvidia.com/cuda-downloads)
2. 根据系统选择对应版本,推荐 11.7 或 12.1
3. 安装完成后可通过 `nvcc --version` 验证

---

## 🔄 支持的平台

| 平台         | 特点说明                           | 推荐人群         |
|--------------|------------------------------------|------------------|
| **Ollama**   | 稳定、自动下载与部署、适配性强       | 初学者、推荐默认 |
| **LM Studio**| 可视化界面、个性化配置、多模型支持   | 高级用户         |

---

## 🐪 Ollama 安装与使用(推荐)

### 📥 下载地址  
👉 [前往官网下载 Ollama](https://ollama.com/download)

### 📦 模型选择与下载
- 推荐模型:`qwen3` 或 `gemma3`
- 模型大小建议根据 GPU 显存选择(如图):

<div align="center">
  <img src="img/ollama.png" width="480"/>
  <p><i>例如:5.2GB 模型需显存 ≥ 5.2GB</i></p>
</div>

### 🖥️ 下载模型命令
打开命令提示符(Win + R → 输入 `cmd` → 回车)  
执行以下命令下载并加载模型:
```bash
ollama run qwen3:8b
```

> ⚠️ 首次执行会自动下载模型,请耐心等待.

下载完成后将看到提示:
```
>>> qwen3:8b running on http://localhost:11434
```

重新打开 LinguaHaru,模型下拉框中将出现:
```
(Ollama)qwen3:8b
```

表示 Ollama 模型安装成功 🎉

---

## 🧠 LM Studio 安装与使用

### 📥 下载地址  
👉 [前往官网下载 LM Studio](https://lmstudio.ai/download)

### 📚 下载模型
1. 打开软件,点击右上角放大镜图标 **"Discover"**
2. 搜索并下载模型(例如 `qwen3`)

### 🧪 启动本地服务
1. 点击左下角菜单 **"Developer"**
2. 启用 `Server Status` → 切换为 `Running`

重新打开 LinguaHaru,模型下拉框中将显示:
```
(LM Studio)qwen3:8b
```

表示 LM Studio 安装成功 ✅

---

## 📬 常见问题

- ❓**模型无法识别?**  
  请确保 Ollama 或 LM Studio 已启动,模型已成功下载并运行
- ❓**显存不足?**  
  请尝试使用更小的模型(如 `qwen1.5:1b`)

