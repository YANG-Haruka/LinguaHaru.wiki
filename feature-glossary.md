# 📘 Glossary Feature Guide | LinguaHaru

Glossaries are one of the most essential tools to ensure consistent and high-quality AI translation.  
**Without a reliable glossary, translations are prone to inconsistency, especially with proper nouns.**

---

## 📌 Feature Overview

A glossary is a user-defined mapping of terms used to enforce **consistent translation of names and terms**, such as:

- Character names
- Locations
- Organizations
- Repeated novel/game-specific terms

Since AI translation has inherent randomness, the same name may be translated differently in various contexts unless a glossary is applied.

---

## 📂 How to Use (Detailed)

Glossary files must be saved in `.csv` format. Example structure:

### ✅ Glossary Format Example

| en        | zh     | ja           |
|-----------|--------|--------------|
| Trump     | 主席   | 大統領       |
| New York  | 纽约   | ニューヨーク |
| Alice     | 爱丽丝 | アリス       |

- First row defines language codes
- Below are term mappings
- Bidirectional matching supported (e.g. en→zh, zh→en)

### 🧠 Example Result

Input:

```
Trump met Alice in New York.
```

With glossary applied:

```
主席在纽约见到了爱丽丝。
```

Without glossary, translations may vary:

- “特朗普在纽约遇见了艾丽丝”
- “川普在纽约遇到了爱丽斯”
- “特朗普和爱丽丝在纽约相遇”

---

## ⚙️ Using Glossary in LinguaHaru

### 📁 Default glossary path

```bash
LinguaHaru/glossary/Default.csv
```

### 📤 Upload a new glossary

1. Click “Upload Glossary”
2. Choose your local `.csv` file
3. File will be stored in `LinguaHaru/glossary`

---

## ⚠️ Notes

- Glossaries are injected into prompts to guide AI
- **Effectiveness is not guaranteed** — some models may ignore them
