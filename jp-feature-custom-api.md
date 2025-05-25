# ⚙️ カスタムAPI設定ガイド｜LinguaHaru

LinguaHaru は OpenAI 互換形式のカスタム API を使用できます（例：Grok、DeepSeek、OpenRouter）。  
ここでは JSON 構成と使い方を紹介します。

---

## ✅ JSON設定形式

以下の形式で `.json` ファイルを作成します：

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

### 📌 項目説明

- `base_url`（必須）：API のベース URL、末尾は `/v1` で終わる必要があります  
  例：
  - `https://api.openai.com/v1`
  - `https://api.deepseek.com/v1`
  - `https://api.openrouter.ai/v1`
  - `https://api.x.ai/v1`

- `model`（必須）：使用するモデル名（例：`gpt-4o`, `grok-3`）

- その他（任意項目）：
  - `top_p`：多様性の調整
  - `temperature`：ランダム性
  - `presence_penalty`, `frequency_penalty`：繰り返し制御

---

## 🔧 Grok API 接続例

### 手順

1. [Grok公式](https://x.ai) にアクセス
2. パラメータを確認：
   - `base_url`：`https://api.x.ai/v1`
   - `model`：`grok-3`

3. 以下内容で `Grok3.json` を作成：

```json
{
    "base_url": "https://api.x.ai/v1",
    "model": "grok-3"
}
```

4. ファイル名を以下のように変更：

```
（Grok）Grok3.json
```

または `Custom.json` を複製してリネーム（**Custom.json は使用不可**）

---

## 🚀 LinguaHaruでの利用方法

1. `.json` を以下に配置：

```
LinguaHaru/config/api_config
```

2. アプリ起動後、「オンラインモード」を選択
3. モデル欄に「（Grok）Grok3」が表示されます
4. APIキーを入力すれば使用可能になります

---

## ⚠️ 注意点

- `base_url` は `/v1` で終わる必要あり `/chat/completions` を含めないこと
- `model` 名は正確に指定
- ファイル名は `(プロバイダ) モデル名.json` を推奨
