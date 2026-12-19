# GitHub Actions CI、PostgreSQL、Docker

> 專案：AI 文件管理平台
> 分支：`feature/ci-docker-postgres`，[PR #13](https://github.com/haowei0818/ai-document-platform/pull/13)（疊在 PR #12 上面）
> 測試數量：74 → 82（SQLite、PostgreSQL 各跑一次都全綠）

---

## 一、今天完成的事

### 1. GitHub Actions CI（持續整合）
CI 就像「自動品管員」：每次 push 或開 PR，GitHub 會開一台乾淨的電腦，裝好套件，跑完所有檢查，再在 PR 上打勾或打叉。

```yaml
strategy:
  matrix:
    database: [sqlite, postgres]     # 同一組測試跑兩次，一次 SQLite、一次 PostgreSQL
services:
  postgres:
    image: postgres:16               # CI 裡臨時開一個 PostgreSQL
```

`matrix`（矩陣）的意思是「同一份工作，換不同條件各做一次」。

### 2. 用 `DATABASE_URL` 切換資料庫
一個字串就包含所有連線資訊：

```
postgres://帳號:密碼@主機:埠號/資料庫名稱
```

沒有額外裝套件，自己寫 `config/database.py`，先寫 8 個測試。

TDD 抓到的小 bug：`sqlite:////data/app.sqlite3`（4 條斜線）用 `urlparse` 拆開後，路徑是 `//data/app.sqlite3`，多了一條斜線。慣例是「拿掉第一條斜線」：4 條斜線代表絕對路徑，3 條代表相對路徑。

### 3. Docker
比喻：Docker 映像檔（image）是「裝好所有東西的便當盒」，在誰的電腦上打開都一樣。docker compose 是「套餐」，一次端出好幾個便當盒（web + 資料庫），還幫它們接好線。

```dockerfile
COPY requirements.txt .
RUN pip install -r requirements.txt   # 先裝套件
COPY . .                              # 再複製程式碼
```

先複製 `requirements.txt` 再複製程式碼：只改程式碼時，裝套件那一層可以直接用快取（cache），build 會快很多。

其他設計：
- 不用 root 執行（`USER app`），被入侵時影響比較小
- gunicorn 只開 1 個 worker、4 個執行緒，因為 Chroma 的本機資料庫不適合多個 process 同時寫入
- `DEBUG=False` 時 Django 不提供 CSS/JS，改用 whitenoise
- 資料放在 volume，`docker compose down` 再 `up` 資料都還在（實際驗證過）

### 4. 驗證
- SQLite：`Ran 82 tests … OK (skipped=2)`
- PostgreSQL 16：`Ran 82 tests … OK (skipped=2)`
- Docker 版跑瀏覽器驗收：24/24 通過
- 用不在 `ALLOWED_HOSTS` 裡的 Host 請求 → `400`

---

## 二、核心概念

- **CI**：讓「測試全綠」變成每次都自動確認的事，而不是靠記得跑
- **12-Factor 的設定原則**：設定（資料庫網址、密碼、DEBUG）放在環境變數，程式碼不用改就能換環境
- **Docker layer cache**：Dockerfile 的每一行是一層，前面的層沒變就不會重做
- **healthcheck + depends_on**：等資料庫真的可以連線了，才啟動 web

---

## 三、待釐清問題

- 要支援很多人同時使用時，Chroma 要怎麼改成 server 模式？
- 正式環境要用 `docker compose` 還是其他方式部署？

---

## 四、下一步

- 確認 PR #13 的 CI 綠燈，在家裡電腦跑一次 `docker compose up --build`
- 下一階段：API 文件（Swagger）、文件改成背景處理、提問頻率限制
