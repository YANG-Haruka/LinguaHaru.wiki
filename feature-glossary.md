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

## 🎯 Example Scenario

Imagine the character name "アレイ". Without a glossary, AI might:

- Translate it as “艾蕾” (female)
- Or as “埃雷” (male)

The title "アレイさん" may become “Miss 艾蕾” or “Mr. 埃雷”, leading to gender confusion and poor reading experience.

By adding the following entry to the glossary:

| ja   | zh   |
|------|------|
| アレイ | 艾蕾 |

AI will use the desired translation consistently.

---

## 📂 Glossary File Format

Glossary files must be in `.csv` format, structured as:

### ✅ Glossary Format Example

| en    | zh   | ja     |
|-------|------|--------|
| Trump | 主席 | 大統領 |

- The first row defines language columns
- From the second row: term mappings
- Bidirectional use is supported

---

## ⚙️ Using Glossary in LinguaHaru

### 📁 Default glossary path

```bash
LinguaHaru/glossary/Default.csv
```

### 📤 Upload a new glossary

1. Click “Upload Glossary”
2. Select your `.csv` file
3. The file will be placed under `LinguaHaru/glossary`

---

## ⚠️ Notes

- Glossaries are injected into prompts to guide AI translation
- **Effectiveness is not guaranteed** — some models may ignore them
