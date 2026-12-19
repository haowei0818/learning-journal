# API 文件、背景處理、API 保護、RAG 品質評估

> 專案：AI 文件管理平台
> 分支：`feature/api-docs-tasks-limits`，[PR #14](https://github.com/haowei0818/ai-document-platform/pull/14)（疊在 PR #13 上面）
> 測試數量：82 → 109（SQLite、PostgreSQL 都全綠）；瀏覽器驗收 25/25（Docker 版、本機版各一次）

---

## 一、今天完成的事

### 1. API 文件（Swagger）
`drf-spectacular` 會讀 serializer 和 view，自動產生 **OpenAPI**（API 規格書的標準格式）。`/api/docs/` 是可以直接試打 API 的網頁。

`APIView` 沒有 serializer，工具猜不到格式，要自己標註：

```python
@extend_schema(
    request=DocumentAskSerializer,
    responses={200: AskAnswerSerializer, 429: ..., 503: OpenApiResponse(ErrorSerializer)},
)
def post(self, request):
```

小插曲：Swagger 預設從 CDN 載入 JS，沒有網路時打不開。改用 sidecar 套件把檔案放在本機。

### 2. 背景處理
比喻：上傳 API 是「櫃台」，只收件、發號碼牌（`pending`）；後場的 worker 負責切段、向量化。

```python
@task
def process_document_task(document_id):     # 參數只放 id：要能存成 JSON
    ...

def enqueue_processing(document):
    mark_pending(document)                    # pending + 清舊段落（不變條件 1）
    process_document_task.enqueue(document.id)
```

TDD 想到的邊界：**文件處理到一半被刪掉怎麼辦？** 原本用 `document.save()` 寫回狀態，被刪掉的文件會出錯，剛寫進去的段落也會留在 Chroma 裡，變成沒有主人的段落。改成：

```python
updated = Document.objects.filter(id=document.id).update(status=new_status)
if not updated:                          # 0 筆 = 文件已經不在了
    delete_document_chunks(document.id)
```

### 3. API 保護
| 功能 | 做法 | 超過時 |
|---|---|---|
| 提問頻率限制 | DRF `UserRateThrottle`，每人每分鐘 20 次 | `429` + `Retry-After` |
| 檔案大小上限 | serializer 的 `validate_file` | `400` |
| 列表分頁 | `PageNumberPagination`，一頁 20 筆 | — |

分頁會改變 API 回應格式（從陣列變成 `{count, next, previous, results}`），所以原本的測試和介面都要一起改。

### 4. Docker 變成 5 個服務
`db`、`chroma`、`migrate`、`web`、`worker`

- 為什麼要 Chroma server？web 和 worker 是兩個 process，本機資料夾模式的 Chroma 不適合多個 process 同時寫入
- 為什麼要 `migrate` 服務？第一次啟動時 web 和 worker 同時跑 migrate，PostgreSQL 出現 `column "name" of relation "django_content_type" does not exist`。兩個人同時改同一張表，就會互相干擾

### 5. RAG 品質評估
題庫 20 題，量兩個指標：
- **命中率**：前 k 個段落裡有沒有正確段落
- **MRR**：正確段落排第 1 名得 1 分、第 2 名得 1/2 分，取平均

展示模式（top-1）：切段 100 字命中率 75%、500 字 85%。切太小，答案容易被切成兩半。

但要誠實面對：題庫太小時，切段一大，段落總數比 top-k 還少，等於每題都拿到全部段落，100% 沒有意義。所以指令會印出警告。

---

## 二、核心概念

- **非同步處理（async processing）**：耗時的工作不要卡在請求裡，用佇列交給 worker
- **競態條件（race condition）**：兩件事同時發生、順序不確定時會出錯（處理途中被刪、同時遷移）
- **Throttling（節流）**：限制頻率，保護成本有上限的資源（Gemini 免費額度）
- **量化評估**：用數字比較方案，而不是用感覺

---

## 三、待釐清問題

- 頻率限制的計數存在每個 process 自己的記憶體，2 個 gunicorn process 時是各算各的，要怎麼改成共用（資料庫 cache？）
- 背景工作失敗要不要自動重試？重試幾次？
- 用 Gemini 跑評估時，要怎麼控制免費額度的用量？

---

## 四、下一步

- 在家裡電腦用 Gemini 跑 `python manage.py evaluate_rag`，把結果補進 `docs/rag-evaluation.md`
- 依序合併 PR #12 → #13 → #14
