# ITStory — 團隊技術大紀元時間軸 系統規劃書（Proposal）

> 本文件彙整目前已經確認的需求、系統架構、資料模型、LLM 歸納策略與 Apple HIG 視覺規範，作為開始正式撰寫程式碼前的對齊基準。  
> 介面設計方向請搭配同目錄下的互動原型預覽：[design-preview.html](./design-preview.html)（可直接用瀏覽器雙擊開啟）。

---

## 1. 專案願景與核心目標

研發團隊每天在 **Jira** 與 **GitLab** 產生大量的票據異動與程式碼提交，但這些紀錄往往散落各處、充斥技術細節，導致：
- 工程師、PM 或主管想回顧「過去一週／一月／一年團隊到底交付了什麼」時，難以快速取得全貌。
- 單看 Git commit message 很難理解業務背景；單看 Jira 又無法確定程式碼是否真的合入主線。

**ITStory** 的目標是打造一個內部專屬的**「團隊技術大紀元（Engineering Chronicle）」**：
1. **每日脈絡化**：以「天（`YYYY-MM-DD`）」為時間軸節點，清楚呈現每天發生的關鍵變化。
2. **AI 提煉變更與效益**：透過公司內部的 **LLM Gateway**，將冷冰冰的 commits 與 Jira 單據轉譯為人話——明確列出**「執行了哪些 Change」**以及**「帶來什麼效益（Impact）」**。
3. **雙來源卡片區隔**：清楚區分「有綁定 Jira Ticket 的需求交付」與「直接合入 GitLab `main` 的工程／維運變更」，避免漏掉 hotfix 與基礎設施改善。
4. **完全可溯源**：每張 AI 歸納卡片都附上原始 Jira 單號、Commit SHA 與 Merge Request 連結，杜絕 AI 幻覺。

---

## 2. 已確認的需求規格

### 2.1 資料來源與連線環境
| 項目 | 已確認規格 |
| :--- | :--- |
| **Jira 環境** | 公司自架 **Jira Server / Data Center**（REST API v2），使用 **PAT（Personal Access Token）** 認證 |
| **GitLab 環境** | 公司自架 **GitLab**（REST API v4），使用 **PAT**（`PRIVATE-TOKEN`）監聽設定檔指定的 Repo 清單與 `main` 分支（支援個別 Repo 覆寫分支） |
| **LLM 服務** | 公司內部 **LLM Gateway + Token**（OpenAI-compatible `/chat/completions` 介面） |
| **同步機制** | 定期排程 **Polling（Cron）** ＋ 支援 **Backfill 歷史回溯匯入** |
| **設定管理** | 透過 `config.yaml`（Repo 清單、分支、Jira JQL、時區、排程）＋ `.env`（URL、Token、CA 憑證）管理；**網頁端純唯讀瀏覽** |

### 2.2 介面與瀏覽體驗
- **時間軸排版（Apple 官網滾動式中央主軸）**：以**畫面中央一條垂直主軸線**為骨幹，隨著滑鼠滾輪往下捲動，中央光束會依捲動進度向下點亮，每日日期膠囊置中跨越主軸，變更卡片則從中央主軸**左右交替（左 → 右 → 左 → 右）平滑長出**（行動裝置或窄螢幕自動收合為單欄向右展開）。
- **時間軸粒度**：以「**天**」為日期節點（居中膠囊標示日期與當日變更總數）。
- **Time Range 下拉式選單**：置頂毛玻璃導覽列提供下拉選單切換 **`Week`（近 7 天）**、**`Month`（近 30 天）**、**`Year（近 1 年）`**，統計看板與中央時間軸即時連動更新。
- **三種視覺區分的 Card Type**：
  1. **Type A — Jira 關聯變更卡（`jira_linked`）**：有對應 Jira Key（如 `PAY-412`）的 commit / MR，結合 Jira 描述與程式碼變更產出卡片。
  2. **Type B — GitLab 直接變更卡（`direct_gitlab`）**：沒有 Jira Key、直接 commit 或 Merge Request 進 `main` 分支的變更。
  3. **Type C — 團隊便利貼卡（`sticky_note`，方案 C）**：來自右下角「團隊便利貼牆」並勾選「同步釘選到時間軸」的里程碑／公告／復盤便利貼，與系統變更融合於同一條大紀元時間軸。
- **方案 C — Sticky 留言板與卡片註記**：
  - 右下角毛玻璃浮動按鈕開啟 **Sticky Board 滑出抽屜**，可發佈彩色便利貼並選擇是否釘選至指定日期的時間軸。
  - 每張時間軸卡片底部支援展開 **單卡註記（Card Comments）**，免帳號登入、瀏覽器記住暱稱即可快速留言互動（後端可選配 `ADMIN_PIN` 作為刪除管理保護）。
- **多語系 i18n（繁體中文 `zh-TW` / English `en`）**：置頂導覽列提供即時語系切換按鈕，除了介面元件與日期格式雙語切換外，LLM 歸納卡片亦同步產出繁體中文與英文欄位。
- **多維度篩選**：卡片類型切換（全部 / Jira 關聯 / GitLab 直接 / 團隊便利貼）、Repo 下拉篩選、關鍵字全文搜尋。
- **視覺風格**：參考 **Apple Human Interface Guidelines (HIG)** 的配色、系統字型、卡片圓角與留白，支援淺色與深色模式。

---

## 3. 系統架構與資料流

採用**單一 Docker 容器**部署（**Next.js App Router + TypeScript + SQLite**），不依賴外部資料庫服務，內網維運成本極低：

```mermaid
flowchart TD
    CFG["config.yaml + .env<br/>(Repo 清單 / JQL / PAT / LLM Gateway)"] --> WORKER

    subgraph CONTAINER["ITStory 單一 Docker 容器"]
        WORKER["1. Sync Worker (Cron / Backfill CLI)"]
        CORR["2. Daily Correlator<br/>(按時區分天 + 擷取 Jira Key + 計算 input_hash)"]
        LLM["3. LLM Gateway Summarizer<br/>(Structured JSON 歸納變更與效益)"]
        DB[("4. SQLite (WAL)<br/>jira_issues / gitlab_commits / timeline_cards")]
        UI["5. Next.js Web UI & API<br/>(Apple HIG 唯讀時間軸)"]

        WORKER -->|拉取 Jira REST v2 & GitLab REST v4| DB
        WORKER --> CORR
        CORR -->|僅當日 hash 異動時呼叫| LLM
        LLM -->|寫入每日雙類型卡片| DB
        DB --> UI
    end

    JIRA["自架 Jira Server / DC (PAT)"] -.-> WORKER
    GITLAB["自架 GitLab API v4 (PAT)"] -.-> WORKER
    GW["公司 LLM Gateway (Token)"] -.-> LLM
```

### 核心處理邏輯
1. **Commit 與 MR 拉取**：Worker 依 `config.yaml` 針對每個 Repo 拉取 `main` 分支在時間窗內的 commits，並反查該 commit 關聯的 Merge Request（取得 MR 標題與連結）。
2. **Jira Key 關聯與補齊**：從 Commit Message 與 MR 標題用正則（預設 `[A-Z][A-Z0-9]+-\d+`）擷取 Jira Key，除了依 JQL 拉取票據外，也會主動補抓 commit 中提到的 Jira 單，確保跨專案 ticket 不會遺漏。
3. **每日分流（`jira_linked` vs `direct_gitlab`）**：
   - 依設定時區（預設 `Asia/Taipei`）把 commits 歸入對應的 `day_key`（`YYYY-MM-DD`）。
   - 同一天內有帶 Jira Key 的 commits → 搭配對應 Jira Issue 細節進入 **`jira_linked` 歸納組**。
   - 同一天內沒帶 Jira Key 的 commits → 進入 **`direct_gitlab` 歸納組**。
4. **Hash 快取防重複呼叫**：分別對當天的 `jira_linked` 與 `direct_gitlab` 原始輸入計算 SHA-256 `input_hash`。若後續排程發現當天資料沒變動，**直接跳過 LLM 呼叫**，節省 Token 費用且確保重跑安全冪等。

---

## 4. 資料模型與 LLM 歸納策略

### 4.1 SQLite 核心資料表規劃
| 資料表 | 用途 | 關鍵欄位 |
| :--- | :--- | :--- |
| `jira_issues` | 儲存拉取的 Jira 票據脈絡 | `key (PK)`, `summary`, `description`, `issue_type`, `status`, `fix_versions_json`, `url`, `updated_at` |
| `gitlab_commits` | 儲存監聽分支的 commits 與 MR | `id (repo:sha PK)`, `repo_path`, `branch`, `short_sha`, `title`, `author_name`, `day_key`, `jira_keys_json`, `mr_iid`, `mr_url` |
| `timeline_cards` | LLM 產出的每日雙語歸納卡片 | `id (PK)`, `day_key`, `card_type ('jira_linked' \| 'direct_gitlab')`, `title_zh`, `title_en`, `changes_zh_json`, `changes_en_json`, `impact_zh`, `impact_en`, `impact_category`, `jira_keys_json`, `commit_ids_json`, `input_hash` |
| `sticky_notes` | 團隊便利貼牆與釘選時間軸之便利貼 | `id (PK)`, `author`, `title`, `content`, `color`, `pinned_to_timeline`, `day_key`, `created_at` |
| `card_comments` | 單張時間軸卡片（含便利貼）底下的團隊註記 | `id (PK)`, `card_id`, `author`, `content`, `created_at` |
| `day_digest_state` | 記錄每日兩組輸入的最後 hash | `day_key (PK)`, `jira_linked_hash`, `direct_gitlab_hash`, `last_synthesized_at` |
| `sync_runs` | 記錄每次同步或回溯執行結果 | `id`, `mode`, `started_at`, `finished_at`, `status`, `commits_count`, `cards_generated` |

### 4.2 LLM Gateway 輸出契約（雙語 Structured JSON）
我們會針對 `jira_linked` 與 `direct_gitlab` 使用不同的 System Prompt，要求 LLM Gateway 一次回傳繁體中文（`zh`）與英文（`en`）雙語結構化 JSON，確保切換語系時卡片內容也能同步翻譯：

```json
{
  "cards": [
    {
      "zh": {
        "title": "結帳金流 3DS 驗證非同步重試機制上線",
        "changes": [
          "於 Payment Service 新增 3DS Webhook 冪等驗證與指數退避重試佇列",
          "補齊發卡行逾時（Timeout > 8s）時的自動狀態對帳補償排程"
        ],
        "impact": "將跨行 3DS 驗證失敗率由 3.4% 降至 0.4%，預估每月可挽回約 180 筆異常中斷交易。"
      },
      "en": {
        "title": "Async 3DS Verification Retry Queue Shipped",
        "changes": [
          "Added idempotent 3DS webhook verification and exponential backoff retry queue",
          "Implemented automated reconciliation job when issuer bank times out (> 8s)"
        ],
        "impact": "Reduced cross-bank 3DS failure rate from 3.4% to 0.4%, recovering ~180 transactions/month."
      },
      "impactCategory": "stability",
      "jiraKeys": ["PAY-412"],
      "commitShas": ["a104f92", "b218c31"]
    }
  ]
}
```
> **降級保護**：若某次 LLM Gateway 暫時不可用或回傳格式異常，系統會自動降級使用規則式摘要（Rule-based fallback），保留原始標題與對應連結，確保時間軸不中斷。

---

## 5. UI / UX 視覺設計規範（Apple HIG 風格）

> 實際排版與互動感受請開啟 [design-preview.html](./design-preview.html) 檢視。

### 5.1 字型與色彩系統
- **字型堆疊**：`-apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", "PingFang TC", sans-serif`；Jira Key 與 Commit SHA 統一使用 `"SF Mono", ui-monospace, monospace`。
- **淺色模式（預設）**：畫布 `#F5F5F7`、卡片 `#FFFFFF`（`18px` 圓角＋極細邊框 `rgba(0,0,0,0.07)`）、主文字 `#1D1D1F`、次文字 `#6E6E73`、頂部毛玻璃導覽列 `backdrop-filter: saturate(180%) blur(20px)`。
- **深色模式**：畫布 `#000000`、卡片 `#1C1C1E`、次表面 `#2C2C2E`、主文字 `#F5F5F7`、次文字 `#98989D`。

### 5.2 中央主軸滾動動效、三類型 Card 與 Sticky 抽屜設計
- **中央時間主軸**：桌面版（`>= 860px`）採 `1fr | 64px | 1fr` 對稱三欄網格，中央主軸帶一條隨滑鼠滾動即時伸長的漸層進度光束；每張卡片進入視窗時由中央節點延伸水平分支線並向左右兩側彈出顯示（`IntersectionObserver` + `cubic-bezier(0.22, 1, 0.36, 1)`）。
- **右下角浮動 Sticky Board**：不破壞時間軸對稱感，點擊後從右側滑出毛玻璃抽屜，可發佈彩色便利貼並自由切換是否釘選至時間軸。

| 視覺維度 | Type A：Jira 關聯變更卡 (`jira_linked`) | Type B：GitLab 直接變更卡 (`direct_gitlab`) | Type C：團隊便利貼卡 (`sticky_note`) |
| :--- | :--- | :--- | :--- |
| **頂部漸層線與主軸節點** | Apple System Blue (`#0071E3` → `#30B0C7`) | Apple Indigo (`#5856D6` → `#AF52DE`) | Apple Amber (`#FF9500` → `#FFCC00`) |
| **卡片底色與徽章** | 純白卡片 ＋ `Jira 關聯變更` 藍底徽章 | 純白卡片 ＋ `GitLab 直接變更` 紫底徽章 | Apple Notes 暖黃紙張 (`#FFFBEB` / `#2B2413`) ＋ `團隊便利貼` 橘底徽章 |
| **核心標籤區** | 可點擊的 `Jira Key` + 狀態（如 `PAY-412 · Done`） | `Repo 名稱 · main` 分支徽章 | 釘選日期標籤（如 `2026-12-07`） |
| **互動區塊** | 變更條列 ＋ 效益區塊 ＋「原始依據抽屜」＋「單卡註記」 | 變更條列 ＋ 效益區塊 ＋「原始依據抽屜」＋「單卡註記」 | 便利貼標題與內文 ＋「單卡註記」 |

---

## 6. 分階段實作計畫

1. **Phase 1 — 專案骨架與資料層**：建立 Next.js + TypeScript + Tailwind + SQLite 資料表、`config.yaml` / `.env` 讀取器。
2. **Phase 2 — 同步與 LLM Gateway 引擎**：實作自架 Jira v2（PAT）與自架 GitLab v4（PAT）Connector、按天分流與 `input_hash` 去重快取、LLM Gateway 歸納與降級邏輯、Cron Worker 與 Backfill CLI。
3. **Phase 3 — Apple HIG 時間軸前端**：依確認後的 `design-preview.html` 樣式實作響應式元件（Time Range 下拉選單、分段篩選器、Bento 統計列、雙類型 Card 與證據抽屜）。
4. **Phase 4 — Docker 打包與驗證**：補齊 `Dockerfile`、`docker-compose.yml`、單元測試，並在你的環境進行真實 PAT 連線測試。

---

## 7. 待討論與確認事項（Open Questions）

在進入程式碼實作前，想跟你確認以下 4 個細節：

1. **沒有 Commit 的「純 Jira 狀態異動」**：如果某一天只有人在 Jira 把單據改狀態（例如從 `In Progress` 改為 `Won't Do` 或純企劃討論），但當天沒有任何 GitLab `main` commit，這類事件預設**不顯示在程式碼變更時間軸**（可在 `config.yaml` 保留開關），是否符合你的預期？
2. **單日有多個獨立變更時的卡片顆粒度**：同一天如果同時修了一個 bug 又上了一個新功能（不同 Jira 單或不同 Repo），目前設計是「**一天底下拆成多張主題 Card**」，這樣每張卡的變更與效益會最聚焦；還是你偏好固定合併為「一天一張大卡」？
3. **LLM Gateway 的認證標頭與模型名稱**：你們公司的 LLM Gateway 是標準 OpenAI `Authorization: Bearer <token>` 嗎？還是自訂 Header（例如 `api-key` 或 `X-API-Key`）？另外是否已確定使用的 Model 名稱？
4. **歷史回溯（Backfill）天數**：首次啟用時希望往回抓幾天（例如 `30 天` 或 `90 天`）來產生初始大紀元時間軸？
