# 網頁操作介面、展示模式、後端補強

> 專案：AI 文件管理平台
> 分支：`feature/web-ui-and-hardening`，[PR #12](https://github.com/haowei0818/ai-document-platform/pull/12)
> 測試數量：51（開始前）→ 74（預設 72 個執行、2 個整合測試跳過）
> 瀏覽器驗收：24 項檢查全部通過

---

## 一、今天完成的事

### 1. 網頁操作介面（`frontend/`）
以前只能用 curl 操作，面試官要試用得先看懂 API。現在打開 `/` 就有一個網頁：

```
登入 / 註冊 → 左邊「我的文件」：拖曳上傳、狀態標籤、↻ 重新處理、✕ 刪除（要按兩下）
            → 右邊「提問」：問題和回答像聊天一樣排列，回答下面列出來源文件
```

做法刻意保持簡單：Django template + 原生 JavaScript，**不需要 Node、不需要打包工具**，`runserver` 就能用。介面只呼叫原本就有的 API，不為它另外開私有 API。

安全的小細節：所有使用者輸入和後端回傳的文字都用 `textContent` 放進畫面，不用 `innerHTML`。

```javascript
q.textContent = question;   // 就算問題裡有 <script>，也只會被當成文字顯示
```

### 2. 展示模式（`LLM_BACKEND=fake`）
問題：沒有 Gemini API key 的人（例如面試官）clone 下來無法體驗問答。

解法：只換掉最底層的「Gemini client」，LLM Service 的重試、錯誤分類、log 全部照常運作。

```python
def _create_client(self):
    backend = getattr(settings, 'LLM_BACKEND', 'gemini')
    if backend == 'fake':
        from .fake_gemini import FakeGeminiClient
        return FakeGeminiClient()          # 長得跟 genai.Client 一樣，有 .models
    ...
```

假 client 的向量用 **feature hashing（特徵雜湊）**：把文字拆成單字和雙字詞，每個詞用 md5 算出一個位置，在那個位置 +1。兩段文字共用的詞越多，向量就越像。

比喻：真的 Gemini 是請翻譯社翻譯；假 client 是查一本固定的字典。翻得不漂亮，但隨時查得到、不用錢。

向量維度不同（假的 256、Gemini 3072），同一個 Chroma 資料夾混用會出錯，所以展示模式存在 `chroma_db_demo/`。

### 3. 後端補強（每一項都先寫測試、看到紅燈才改）

| 項目 | 原本 | 現在 |
|---|---|---|
| 註冊密碼 | `1234` 也能註冊 | 套用 Django 的密碼強度檢查，錯誤訊息是繁體中文 |
| 不支援的副檔名 | 收下來，處理時才變 `failed` | 上傳當下就回 `400` |
| 大寫副檔名 `NOTES.TXT` | 讀不到內容 → `failed` | 不分大小寫 |
| 文件列表順序 | 沒有指定 | 新到舊 |
| access token 過期（預設 5 分鐘） | 只能重新登入 | 新增 `token/refresh/`，介面自動續期 |
| `SECRET_KEY` | 寫死在 settings | 讀環境變數，沒設定才用開發用的 key |

### 4. 瀏覽器驗收抓到的 bug：沒有 API key 時問答回 500
用 Playwright 開真的 Chrome 把介面從頭到尾操作一遍。開一台「沒有 API key」的伺服器測 503 畫面時，發現問答回的是 **500**。

原因：`genai.Client()` 在沒有 key 時丟的是 `ValueError`，不是 `errors.APIError`。重試迴圈只接 `APIError` 和網路錯誤，所以 `ValueError` 一路往外噴，變成 500。

修法：先寫測試重現（紅燈：`ValueError: No API key was provided`），再讓「沒有 key」直接轉成 `LLMUnavailableError`，並在 log 提示「去設定 key，或改用展示模式」。

**和 T7 的故事一樣：測試全綠不代表真的能用，要在真實環境操作一次。**

---

## 二、核心概念

- **依賴反轉的好處又一次出現**：因為所有 AI 呼叫都經過 LLM Service，加展示模式只要改一個函式，其他程式完全不用動
- **在入口就擋掉錯誤的輸入**：不支援的格式在 serializer 就回 400，比收下來再變 `failed` 清楚，也不會留下一筆沒用的資料
- **Feature hashing**：不用訓練模型，也能把文字變成「相似的文字比較接近」的向量
- **JWT 的 access / refresh**：access 短命（5 分鐘）用來呼叫 API；refresh 長命（1 天）只用來換新的 access
- **護欄比提醒可靠**：加了 `ruff.toml`，沒用到的 import 這類問題交給工具擋

---

## 三、待釐清問題

- 展示模式的 log 還是寫 `model=gemini-embedding-001`，要不要改成顯示 `fake`？
- JWT 存在 `localStorage` 有被 XSS 偷走的風險，要公開上線時改成 HttpOnly cookie 要動哪些地方？
- `DJANGO_DEBUG=false` 時靜態檔要怎麼提供（whitenoise？）

---

## 四、下一步

- 在家裡電腦用真的 Gemini key 跑一次：`RUN_LLM_INTEGRATION=1 python manage.py test documents.test_integration`，再從介面上傳一份 PDF 並提問
- 確認沒問題後合併 PR #12
- 把介面截圖放進 104 的專案作品
