# 🚀 Quick Start｜LinguaHaru Basic Tutorial

> This tutorial helps you complete your first high-quality AI translation in the shortest time possible.  
> Estimated reading time: **~15 minutes** (for users familiar with basic computer operations)

---

## 🧩 About This Tutorial

This guide focuses on **practical steps** to get started quickly.  
It does not cover advanced features or optimization techniques, which will be detailed in future advanced tutorials.

---

## 🎯 Overview & Prerequisites

LinguaHaru is designed to:
- Provide **high-quality multi-format AI translation** with **minimal setup**
- Support both local and online models
- Enable LAN sharing, glossary control, and auto-retry features

Full experience takes **about 5 minutes**.

---

## 📦 Local Models or Online APIs

LinguaHaru supports two modes:

| Type            | Advantages              | Requirements            | Reference                |
|-----------------|--------------------------|--------------------------|---------------------------|
| **Local Models** | Free, offline, controllable | Requires GPU or strong hardware | [Local Setup](zh-api-local.md) |
| **Online APIs**  | Easy to use, no hardware  | Some services may require payment | [API Setup](zh-api-online.md) |

---

## 📄 Supported File Formats

- 📄 DOCX / 📊 XLSX / 📑 PPTX  
- 📰 PDF / 📝 TXT / 🎬 SRT / 📘 Markdown

> Some formats (like PDF or Markdown) may not retain layout perfectly or may not extract all text.

See: [Supported Formats](zh-supported-formats.md)

---

## ⚙️ Workflow (Step-by-Step)

1. Visit [Releases Page](https://https://github.com/YANG-Haruka/LinguaHaru/releases) and download the latest version of LinguaHaru  
2. Extract to any folder and double-click `LinguaHaru.exe`  
3. Set **source language** and **target language** (e.g., Chinese → English)  
4. Choose a model:
   - Local model will be auto-detected (e.g., `qwen3:8b`-> (Ollama) qwen3:8b)
   - For online model, select and enter your API key  
5. Click **“Upload File”** and select your document  
6. Click **“Translate”** to begin  
7. After translation:
   - Click “Download Translated File”
   - Or find results in the `/result/` folder

---

## 🛠️ Settings & Features

### 🔁 Max Retry Attempts (default: 4)

Auto-detects missing or failed translations and retries:

- Higher = better accuracy
- Lower = faster speed

---

### 🌐 LAN Mode

- Allows other PCs on the same network to access the translator
- Great for small teams or home networks

See: [LAN Mode](zh-feature-lan-mode.md)

---

### 📘 Glossary Support

- Enforce consistent terms and naming
- Glossary entries override AI prediction

See: [Glossary](zh-feature-glossary.md)

---

### ⏯️ Resume & Stop Translation

- You can pause translation during processing
- If stopped or crashed, resume from where you left off

Helps avoid repeating the whole process.
