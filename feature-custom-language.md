# 🌍 Custom Language Feature | LinguaHaru

Linguaharu supports defining and using additional languages not listed by default through the **Custom Language** feature.  
This allows expanded multi-language support with models like Qwen2.5, Qwen3, Gemini, and others.

---

## ✅ How to Add a Custom Language

1. In the source or target language selector, scroll to the bottom and click:

   ```
   + Add Custom…
   ```

2. Enter a display name for your new language, for example:

   ```
   Bahasa Indonesia
   ```

3. Click “Create New Language” — it will now appear in the dropdown and can be used in translation tasks.

---

## 📘 Glossary Support for Custom Language

If using a glossary, be sure the **language code matches** the new language name exactly:

```
Bahasa Indonesia
```

Glossary terms will then apply correctly during translation.

---

## ⚠️ Notes

1. Custom languages only work if **your selected model supports that language**  
   - We recommend Qwen2.5 (30+ languages), Qwen3 (100+ languages), etc.

2. Prompt templates are built in English — **translation output may occasionally contain English phrases**