# 📊 Excel Translation Modes | LinguaHaru

LinguaHaru provides two translation modes for Excel files, optimized for different file sizes and content types.

---

## ✅ Comparison Table

| Mode    | Technology Used | Advantages                            | Limitations                     |
|---------|------------------|----------------------------------------|----------------------------------|
| Mode 1  | XML parsing       | Fast, efficient, best for large files (>1MB) | May lose images or text boxes     |
| Mode 2  | xlwings library   | Preserves formatting and embedded objects | Slower processing speed           |

---

## 🧠 Mode 1 (Recommended by Default)

- Uses structured XML-based parsing
- Fast and memory-efficient; ideal for data-heavy spreadsheets
- **Best for**:
  - Large Excel files
  - Tables with minimal formatting or no images

---

## 🧠 Mode 2 (High-Fidelity)

- Uses the `xlwings` library to access Excel objects directly
- Better support for:
  - Embedded images
  - Text boxes
  - Charts

- **Best for**:
  - Rich-format Excel files
  - Content delivery requiring full layout retention

---

## 🔁 Recommended Workflow

1. Try **Mode 1** first for speed and efficiency
2. If image loss or layout issues occur, switch to **Mode 2**
