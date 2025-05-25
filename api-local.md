# ⚙️ Local Model Setup Guide | LinguaHaru

LinguaHaru supports local large language models (LLMs) for offline, high-speed, and privacy-preserving translation.  
This guide will walk you through setting up local model support on Windows.

---

## 🖥️ Hardware Requirements

- **Requires a dedicated NVIDIA GPU**
- **Recommended VRAM: 6GB or more**
- To check GPU memory:
  1. Open Task Manager (Ctrl + Shift + Esc)
  2. Go to **Performance** → **GPU**
  3. Check "Dedicated GPU Memory"

---

## 🧰 Install CUDA (Optional but Recommended)

Some models benefit from CUDA acceleration for better performance.

1. Visit the [official CUDA download page](https://developer.nvidia.com/cuda-downloads)
2. Choose a compatible version (recommended: 11.7 or 12.1)
3. After installation, run `nvcc --version` to verify

---

## 🔄 Supported Platforms

| Platform     | Description                                | Recommended For  |
|--------------|--------------------------------------------|------------------|
| **Ollama**   | Stable, auto model management, plug & play | Beginners (default) |
| **LM Studio**| GUI, multi-model support, customizable     | Advanced users   |

---

## 🐪 Ollama Installation & Usage (Recommended)

### 📥 Download  
👉 [Download Ollama here](https://ollama.com/download)

### 📦 Model Selection

- Recommended models: `qwen3` or `gemma3`
- Choose a model size that matches your GPU VRAM

<div align="center">
  <img src="img/ollama.png" width="480"/>
  <p><i>Example: 5.2GB model requires ≥ 5.2GB VRAM</i></p>
</div>

### 🖥️ Run the Model

Open command prompt (`Win + R` → `cmd`) and type:

```bash
ollama run qwen3:8b
```

> ⚠️ The model will be automatically downloaded on first run.

If successful, you'll see output like:

```
>>> qwen3:8b running on http://localhost:11434
```

Now restart LinguaHaru. In the model dropdown, you'll see:

```
(Ollama)qwen3:8b
```

You're all set 🎉

---

## 🧠 LM Studio Installation & Usage

### 📥 Download  
👉 [Download LM Studio here](https://lmstudio.ai/download)

### 📚 Get a Model

1. Open LM Studio
2. Click the magnifying glass icon **“Discover”**
3. Search and download a model like `qwen3`

### 🧪 Start the Local Server

1. Click the **Developer** menu at bottom left
2. Toggle `Server Status` to `Running`

Restart LinguaHaru. You should now see:

```
(LM Studio)qwen3:8b
```

✅ Ready to translate.

---

## 📬 FAQ

- ❓**Model not detected?**  
  Ensure Ollama or LM Studio is running and the model is loaded

- ❓**Low VRAM error?**  
  Try using a smaller model like `qwen1.5:1b`
