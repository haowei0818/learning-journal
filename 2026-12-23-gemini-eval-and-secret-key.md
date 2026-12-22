# 用真的 Gemini 跑評估，以及正式環境的 SECRET_KEY 檢查

> 專案：AI 文件管理平台
> PR：[#16 Gemini 評估結果](https://github.com/haowei0818/ai-document-platform/pull/16)、[#17 SECRET_KEY 與 .env.example](https://github.com/haowei0818/ai-document-platform/pull/17)
> 測試數量：153 → 158（SQLite、PostgreSQL 都全綠），覆蓋率 99%

---

## 一、今天完成的事

### 1. 用真的 Gemini 跑評估（在家裡電腦）
- 整合測試 2 個都通過：mock 和真的 Gemini 沒有脫節
- RAG 評估（20 題），只看第 1 名的命中率（vector → hybrid）：

| 切段大小 | vector | hybrid |
|---|---|---|
| 200 | 90% | 90% |
| 500 | 85% | 90% |
| 800 | 95% | 100% |

- 取前 3 名時，命中率全部 100%
- 結論：混合檢索在每種大小都不比純向量差，但 20 題裡只差 1 題，證據還不強，所以程式預設值先不改

小插曲：家裡的專案在 `t10-docker` 分支，有 9 個還沒 commit 的變更。為了不動到它們，用 **git worktree** 另外取出一份 main 來跑。worktree 的比喻：同一本筆記本，多開一個分頁同時看兩個版本，不用撕掉原本那頁。

### 2. 正式環境沒設 SECRET_KEY 就啟動失敗
`SECRET_KEY` 像是蓋在通行證上的印章，被別人知道就能偽造。原本 `DEBUG=false` 又沒設定時，程式會默默改用 repo 裡公開的開發用 key，等於把印章放在網路上。

```python
def secret_key(value, debug):
    value = (value or '').strip()
    if value and value != DEV_SECRET_KEY:
        return value
    if debug:
        return DEV_SECRET_KEY
    raise ImproperlyConfigured('DJANGO_DEBUG 關閉時一定要設定 DJANGO_SECRET_KEY …')
```

TDD 流程：
1. 先寫 5 個測試，紅燈（`ModuleNotFoundError`）
2. 實作後轉綠
3. 暫時把 `raise` 改成 `return`，3 個測試變紅，證明測試有效

另外新增 `.env.example`，列出所有環境變數。

## 二、核心概念
- **Fail fast（快速失敗）**：設定錯了寧可啟動就失敗，也不要帶著危險設定悄悄跑起來
- **量測結果要看樣本數**：20 題差 1 題的 5%，不足以下結論
- **git worktree**：不動到原本工作目錄的情況下，同時取出另一個版本

## 三、待釐清問題
- 題庫要擴充到多少題，hybrid 的差距才算有意義？
- docker compose 的預設 key（`change-me-in-env-file`）也是公開的，要不要在正式部署時也擋掉？

## 四、下一步
- 合併 PR #16、#17
- `t10-docker` 上剩下的變更確認後可以不要了
