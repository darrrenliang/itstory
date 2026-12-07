# ITStory — 團隊技術大紀元時間軸 系統規劃書與技術設計文件（Proposal & TDD）

> 本文件彙整已確認的需求規格、架構決策（ADR）、完整 SQLite 資料模型（DDL）、核心引擎實作細節，以及 Docker Image 與 Helm Chart 部署規範，作為正式進入程式碼實作的技術基準。  
> 介面設計方向與互動體驗請搭配同目錄下的原型預覽：[design-preview.html](./design-preview.html)（可直接用瀏覽器雙擊開啟）。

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

## 2. 已確認的需求規格與架構決策（ADR）

### 2.1 資料來源與連線環境
| 項目 | 已確認規格 |
| :--- | :--- |
| **Jira 環境** | 公司自架 **Jira Server / Data Center**（REST API v2），使用 **PAT（Personal Access Token）** 認證 |
| **GitLab 環境** | 公司自架 **GitLab**（REST API v4），使用 **PAT**（`PRIVATE-TOKEN`）監聽設定檔指定的 Repo 清單與 `main` 分支（支援個別 Repo 覆寫分支） |
| **LLM 服務** | 公司內部 **LLM Gateway + Token**（OpenAI-compatible `/chat/completions` 介面） |
| **資料庫選型** | **SQLite 3（WAL 模式）** 搭配 `better-sqlite3` + Drizzle ORM（掛載 K8s `ReadWriteOnce` Block PVC） |
| **同步機制** | 進程內 **`node-cron`** 定期增量 Polling ＋ **Backfill CLI / 內部 API** 歷史回溯匯入 |
| **設定管理** | 透過 `config.yaml`（Repo 清單、分支、Jira JQL、時區、排程）＋ `.env` / K8s Secret（URL、Token、CA 憑證）管理；**時間軸純唯讀瀏覽** |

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

### 2.3 關鍵架構決策紀錄（ADR）

| ADR 編號 | 決策內容 | 量化評估與取捨理由（Trade-offs） | 必須嚴守的系統邊界（Guardrails） |
| :--- | :--- | :--- | :--- |
| **ADR-01** | **採用內嵌 SQLite（WAL）而非外掛 PostgreSQL** | 以 50～200 人團隊估算，每日約 `50～300` commits、`3～15` 張卡，一年累積 `< 10 萬` 筆 commit，DB 檔案僅 **20～100 MB**。讀取為本地磁碟微秒級延遲、零外部 DB 維運成本。 | 1. K8s 部署強制 `replicas: 1` + `strategy: Recreate`（發版短暫中斷 5–15 秒）。\n2. PVC **必須為 Block Storage RWO**，嚴禁掛載 NFS/SMB。\n3. 透過 `src/server/repositories/` 隔離 SQL，保留未來遷移 PostgreSQL 退路。 |
| **ADR-02** | **採用進程內 `node-cron` 而非 K8s CronJob** | 避免另起 CronJob Pod 掛載同顆 RWO PVC 造成 `Multi-Attach error` 或跨進程 SQLite WAL 檔案鎖衝突；減少額外 K8s 資源與密鑰管理複雜度。 | 1. 透過 Next.js `instrumentation.ts` + `globalThis` 單例守衛防止重複註冊。\n2. 實作記憶體 Mutex ＋ DB `sync_runs` Stale-Lock 逾時回收機制。\n3. 攔截 `SIGTERM` 等待同步收尾與 `WAL checkpoint` 後才退出。 |
| **ADR-03** | **單一容器 Modular Monolith** | Web UI、API Route、Sync Worker、`node-cron` 與 CLI（`migrate`/`backfill`/`backup`）同倉建置，產出單一 Next.js `standalone` + bundled CLI image，開發與線上行為一致。 | 重型同步邏輯不得直接在 API Handler 同步阻塞執行；必須非同步委派給 Sync Lock Manager，且 SQLite 寫入採分批小 Transaction 避免卡住 Event Loop。 |

---

## 3. 系統架構、模組分層與設定規範

```mermaid
flowchart TD
    CFG["config.yaml + .env / K8s Secret"] --> BOOT["Boot Config Validator (Zod)"]
    BOOT --> CRON["instrumentation.ts + node-cron"]
    BOOT --> WEB["Next.js App Router (UI & API)"]

    subgraph POD["ITStory 單一容器 Pod (replicas: 1 / Recreate)"]
        CRON -->|"定時觸發 / 單例 Mutex"| SYNC["Sync Orchestrator"]
        WEB -->|"手動觸發 / Backfill API"| SYNC
        SYNC -->|"1. 拉取 Jira v2 & GitLab v4"| CORR["Daily Correlator\n(主線合入時間 + Jira Key 擷取 + Hash)"]
        CORR -->|"2. 僅當日 input_hash 異動或 fallback"| LLM["LLM Gateway Summarizer\n(Structured JSON + 白名單防幻覺)"]
        LLM -->|"3. Single Transaction Upsert + FTS5"| REPO["Repository Layer (Drizzle ORM)"]
        CRON -->|"每日 Online Backup + WAL Optimize"| BK["Backup Manager"]
        WEB <-->|"查詢時間軸 / Sticky / Comments"| REPO
        REPO <--> DB[("SQLite 3 WAL\n/data/itstory.db")]
        BK -->|"better-sqlite3 .backup()"| BKF[("/data/backups/")]
    end

    JIRA["自架 Jira Server / DC (PAT)"] -.->|"HTTPS + Extra CA"| SYNC
    GITLAB["自架 GitLab API v4 (PAT)"] -.->|"HTTPS + Extra CA"| SYNC
    GW["公司 LLM Gateway (Token)"] -.->|"HTTPS + Extra CA"| LLM
```

### 3.1 專案目錄結構（Modular Monolith）

```text
itstory/
├── config/
│   └── config.example.yaml            # 預設範本（Repo 清單、JQL、排程、時區）
├── charts/itstory/                    # Helm Chart 部署定義（見第 8 節）
├── drizzle/                           # 版本化 SQLite Migration SQL 檔
├── src/
│   ├── instrumentation.ts             # Next.js 啟動鉤子：跑 Migration、註冊 node-cron 與 SIGTERM
│   ├── app/                           # Next.js App Router（前端頁面與 API Routes）
│   │   ├── page.tsx
│   │   └── api/
│   │       ├── healthz/route.ts
│   │       ├── readyz/route.ts
│   │       ├── timeline/route.ts
│   │       ├── repos/route.ts
│   │       ├── sticky-notes/
│   │       ├── comments/
│   │       └── internal/              # /sync, /backup（需 INTERNAL_API_TOKEN）
│   ├── server/
│   │   ├── config/                    # config.yaml + env 載入與 Zod fail-fast 驗證
│   │   ├── db/                        # SQLite 連線池、PRAGMA 初始化、Drizzle schema
│   │   ├── repositories/              # 資料存取邊界（timeline, sync, sticky, comment）
│   │   ├── connectors/                # Jira v2 / GitLab v4 / LLM Gateway HTTP Clients
│   │   ├── pipeline/                  # Correlator、Hash 計算、Summarizer、Fallback 降級器
│   │   ├── scheduler/                 # node-cron 排程器、Mutex/Stale-Lock、Graceful Shutdown
│   │   └── security/                  # ADMIN_PIN / Token 驗證、Rate Limiter、Log Redaction
│   └── cli/                           # 打包為 dist/cli/*.mjs 供容器內維運
│       ├── migrate.ts
│       ├── backfill.ts
│       └── backup.ts
├── Dockerfile
└── package.json
```

### 3.2 `config.yaml` 與 `.env` 設定規範

系統啟動時由 `src/server/config/` 使用 `zod` 進行嚴格型別與必填驗證（Fail-Fast：設定錯就直接拒絕啟動並印出明確欄位錯誤，避免帶病上線）。

```yaml
# config/config.yaml
app:
  timezone: "Asia/Taipei"
  defaultRange: "week"                 # week | month | year

sync:
  cron: "*/30 * * * *"                 # 每 30 分鐘增量同步一次
  runOnStartup: true                   # 容器啟動後是否立即非同步執行一次增量檢查
  overlapMinutes: 120                  # 往回重疊 2 小時抓取，容錯 API 延遲或邊界時差
  initialBackfillDays: 30              # 資料庫為空（無游標）時首次自動回溯天數
  staleLockMinutes: 30                 # 超過 30 分鐘未結束的 running 任務視為異常僵死並回收
  httpTimeoutMs: 15000
  maxConcurrency: 4

jira:
  jql: "updated >= -7d ORDER BY updated DESC"
  keyRegex: "\\b([A-Z][A-Z0-9]+-\\d+)\\b"
  includeStandaloneIssues: false       # 是否顯示「無任何 GitLab commit 的純 Jira 狀態異動」

gitlab:
  defaultBranch: "main"
  ignoreCommitAuthors: ["renovate[bot]", "dependabot[bot]", "gitlab-bot"]
  ignoreCommitTitleRegex: "^(Merge branch|chore\\(release\\):)"
  repos:
    - path: "fintech/payment-service"
      displayName: "Payment Service"
      branch: "main"
    - path: "platform/infra-pipeline"
      displayName: "Infra Pipeline"
    - path: "web/merchant-console"
      displayName: "Web Console"

llm:
  model: "gpt-4o-mini"                 # 依公司 LLM Gateway 實際 model 名稱設定
  promptVersion: "v1"                  # 升級 Prompt 時遞增，會納入 input_hash 觸發重算
  temperature: 0.2
  maxCardsPerDay: 8
  maxCommitsPerBatch: 40               # 單日若超量 commits，自動分批或截斷 diff/body 保護 Token Budget
  fallbackEnabled: true

backup:
  enabled: true
  cron: "15 3 * * *"                   # 每日凌晨 03:15 執行 SQLite Online Backup
  dir: "/data/backups"
  retentionDays: 14
```

**環境變數（`.env` / K8s Secret）**：
- `DB_PATH`：SQLite 檔案路徑，預設 `/data/itstory.db`
- `CONFIG_PATH`：設定檔路徑，預設 `/app/config/config.yaml`
- `JIRA_BASE_URL` / `JIRA_PAT`
- `GITLAB_BASE_URL` / `GITLAB_PAT`
- `LLM_GATEWAY_URL` / `LLM_API_KEY` / `LLM_AUTH_HEADER`（預設 `Authorization`，可覆寫為 `api-key` 等）
- `ADMIN_PIN`（選填，保護便利貼／留言刪除操作）
- `INTERNAL_API_TOKEN`（必填，保護 `/api/internal/sync` 與 `/api/internal/backup`）
- `NODE_EXTRA_CA_CERTS`（選填，指向公司內網 Root CA 憑證，例如 `/etc/ssl/certs/company-ca.crt`）

---

## 4. 資料庫設計（SQLite Production Schema）

### 4.1 SQLite 執行期調校（PRAGMA 規範）

單一程序（Single Process）開啟 SQLite 連線池時，**必須**於建立連線第一時間套用以下 `PRAGMA`，兼顧讀寫並發、斷電安全性與記憶體使用：

```sql
PRAGMA journal_mode = WAL;             -- 允許「多讀單寫」並發，Web 查詢不會被 Sync 寫入阻塞
PRAGMA synchronous = NORMAL;           -- WAL 模式下標準安全與寫入效能平衡點
PRAGMA foreign_keys = ON;              -- SQLite 預設關閉外鍵檢查，必須顯式開啟
PRAGMA busy_timeout = 5000;            -- 若遇短暫鎖競爭最多等待 5 秒，避免立即拋出 SQLITE_BUSY
PRAGMA cache_size = -32000;            -- 配置 32MB Page Cache 加速時間軸與 FTS5 查詢
PRAGMA temp_store = MEMORY;            -- 暫存排序表放記憶體
PRAGMA mmap_size = 134217728;          -- 128MB memory-mapped I/O 加速唯讀掃描
```

- **每日優化**：`backup` 排程完成後順帶執行 `PRAGMA optimize;` 讓 SQLite 更新索引統計資訊。
- **優雅關閉**：收到 `SIGTERM` 並等待 Sync 收尾後，執行 `PRAGMA wal_checkpoint(TRUNCATE);` 將 WAL 寫回主檔並關閉連線。

### 4.2 實體關聯圖（ER Diagram）

```mermaid
erDiagram
    sync_cursors {
        string source_type PK
        string scope_key PK
        string last_synced_at
    }
    jira_issues {
        string issue_key PK
        string summary
        string status
        string raw_hash
    }
    gitlab_merge_requests {
        string id PK
        string repo_path
        integer mr_iid
        string merged_at
    }
    gitlab_commits {
        string id PK
        string repo_path
        string sha
        string day_key
        string mr_id FK
    }
    day_digest_state {
        string day_key PK
        string card_type PK
        string input_hash
        string synthesis_mode
    }
    timeline_cards {
        string id PK
        string day_key
        string card_type
        string group_key
        string status
        string impact_category
    }
    timeline_card_commits {
        string card_id PK
        string commit_id PK
    }
    timeline_card_jira_issues {
        string card_id PK
        string issue_key PK
    }
    timeline_card_repos {
        string card_id PK
        string repo_path PK
    }
    sticky_notes {
        string id PK
        string day_key
        string color
        boolean pinned_to_timeline
    }
    card_comments {
        string id PK
        string target_type
        string target_id
        string author
    }
    sync_runs {
        string id PK
        string mode
        string status
        string started_at
    }

    gitlab_merge_requests ||--o{ gitlab_commits : "links via mr_id"
    timeline_cards ||--|{ timeline_card_commits : "cites"
    gitlab_commits ||--o{ timeline_card_commits : "referenced by"
    timeline_cards ||--o{ timeline_card_jira_issues : "cites"
    jira_issues ||--o{ timeline_card_jira_issues : "referenced by"
    timeline_cards ||--|{ timeline_card_repos : "belongs to"
    timeline_cards ||--o{ card_comments : "has comments"
    sticky_notes ||--o{ card_comments : "has comments"
```

### 4.3 完整 SQLite DDL

所有時間欄位統一儲存 **UTC ISO-8601 字串**（`YYYY-MM-DDTHH:MM:SS.sssZ`），確保字典序比較與時區換算零歧義；需要依日期分組的欄位則額外正規化儲存 **`day_key`（`YYYY-MM-DD`，已換算為 `config.yaml` 指定時區）**。

```sql
-- ============================================================
-- 1. 來源層（Raw & Cursor Data）
-- ============================================================

CREATE TABLE IF NOT EXISTS sync_cursors (
  source_type     TEXT NOT NULL CHECK (source_type IN ('gitlab_commits', 'jira_jql')),
  scope_key       TEXT NOT NULL,               -- 例如 'fintech/payment-service:main' 或 'default_jql'
  last_synced_at  TEXT NOT NULL,
  cursor_meta     TEXT,                        -- JSON: 保留分頁/ETag 擴充資訊
  updated_at      TEXT NOT NULL,
  PRIMARY KEY (source_type, scope_key)
);

CREATE TABLE IF NOT EXISTS jira_issues (
  issue_key          TEXT PRIMARY KEY,         -- 例如 'PAY-412'
  project_key        TEXT NOT NULL,
  summary            TEXT NOT NULL,
  description        TEXT NOT NULL DEFAULT '',
  issue_type         TEXT NOT NULL DEFAULT '',
  status             TEXT NOT NULL DEFAULT '',
  priority           TEXT NOT NULL DEFAULT '',
  fix_versions_json  TEXT NOT NULL DEFAULT '[]',
  url                TEXT NOT NULL,
  updated_at         TEXT NOT NULL,
  raw_hash           TEXT NOT NULL,            -- 欄位變更比對用，決定受影響的 day_key 是否需重算
  fetched_at         TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS gitlab_merge_requests (
  id                TEXT PRIMARY KEY,          -- '{repo_path}!{mr_iid}'
  repo_path         TEXT NOT NULL,
  mr_iid            INTEGER NOT NULL,
  title             TEXT NOT NULL,
  description       TEXT NOT NULL DEFAULT '',
  author_name       TEXT NOT NULL DEFAULT '',
  target_branch     TEXT NOT NULL,
  web_url           TEXT NOT NULL,
  merged_at         TEXT,
  merge_commit_sha  TEXT,
  fetched_at        TEXT NOT NULL,
  UNIQUE (repo_path, mr_iid)
);

CREATE INDEX IF NOT EXISTS idx_mr_repo_merge_sha
  ON gitlab_merge_requests (repo_path, merge_commit_sha);

CREATE TABLE IF NOT EXISTS gitlab_commits (
  id              TEXT PRIMARY KEY,            -- '{repo_path}:{sha}'
  repo_path       TEXT NOT NULL,
  repo_display    TEXT NOT NULL,
  branch          TEXT NOT NULL,
  sha             TEXT NOT NULL,
  short_sha       TEXT NOT NULL,
  title           TEXT NOT NULL,
  message         TEXT NOT NULL,
  author_name     TEXT NOT NULL,
  author_email    TEXT NOT NULL DEFAULT '',
  committed_at    TEXT NOT NULL,               -- Git commit 時間 (UTC)
  effective_at    TEXT NOT NULL,               -- COALESCE(mr.merged_at, committed_at) (UTC)
  day_key         TEXT NOT NULL,               -- 依設定時區轉換之 'YYYY-MM-DD'
  web_url         TEXT NOT NULL,
  mr_id           TEXT REFERENCES gitlab_merge_requests(id) ON DELETE SET NULL,
  jira_keys_json  TEXT NOT NULL DEFAULT '[]',  -- 從 commit + MR 標題擷取並排序的 JSON array
  is_ignored      INTEGER NOT NULL DEFAULT 0 CHECK (is_ignored IN (0, 1)),
  fetched_at      TEXT NOT NULL,
  UNIQUE (repo_path, sha)
);

CREATE INDEX IF NOT EXISTS idx_commits_day_ignored
  ON gitlab_commits (day_key, is_ignored);

CREATE INDEX IF NOT EXISTS idx_commits_repo_day
  ON gitlab_commits (repo_path, day_key);

-- ============================================================
-- 2. 歸納與展現層（Timeline Cards & Junctions）
-- ============================================================

CREATE TABLE IF NOT EXISTS day_digest_state (
  day_key          TEXT NOT NULL,
  card_type        TEXT NOT NULL CHECK (card_type IN ('jira_linked', 'direct_gitlab')),
  input_hash       TEXT NOT NULL,              -- SHA-256(canonical_input + prompt_version)
  synthesis_mode   TEXT NOT NULL CHECK (synthesis_mode IN ('llm', 'fallback')),
  prompt_version   TEXT NOT NULL,
  model_name       TEXT NOT NULL,
  synthesized_at   TEXT NOT NULL,
  PRIMARY KEY (day_key, card_type)
);

CREATE INDEX IF NOT EXISTS idx_digest_mode
  ON day_digest_state (synthesis_mode);        -- 快速找出 fallback 紀錄並在下次排程補算

CREATE TABLE IF NOT EXISTS timeline_cards (
  id               TEXT PRIMARY KEY,           -- UUIDv7 / ULID（重算匹配 group_key 時保留原 id）
  day_key          TEXT NOT NULL,              -- 'YYYY-MM-DD'
  card_type        TEXT NOT NULL CHECK (card_type IN ('jira_linked', 'direct_gitlab')),
  group_key        TEXT NOT NULL,              -- 穩定鍵，例如 '2026-12-07:jira:PAY-412' 或 '2026-12-07:direct:infra-pipeline:0'
  status           TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'archived')),
  sort_order       INTEGER NOT NULL DEFAULT 0,
  title_zh         TEXT NOT NULL,
  title_en         TEXT NOT NULL,
  changes_zh_json  TEXT NOT NULL,              -- JSON string[]
  changes_en_json  TEXT NOT NULL,              -- JSON string[]
  impact_zh        TEXT NOT NULL,
  impact_en        TEXT NOT NULL,
  impact_category  TEXT NOT NULL CHECK (
    impact_category IN ('stability', 'performance', 'dx', 'security', 'feature', 'maintenance')
  ),
  synthesis_mode   TEXT NOT NULL CHECK (synthesis_mode IN ('llm', 'fallback')),
  input_hash       TEXT NOT NULL,
  created_at       TEXT NOT NULL,
  updated_at       TEXT NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_cards_day_status_type
  ON timeline_cards (day_key DESC, status, card_type, sort_order);

CREATE UNIQUE INDEX IF NOT EXISTS uq_cards_active_group
  ON timeline_cards (day_key, card_type, group_key)
  WHERE status = 'active';

CREATE TABLE IF NOT EXISTS timeline_card_commits (
  card_id     TEXT NOT NULL REFERENCES timeline_cards(id) ON DELETE CASCADE,
  commit_id   TEXT NOT NULL REFERENCES gitlab_commits(id) ON DELETE CASCADE,
  PRIMARY KEY (card_id, commit_id)
);

CREATE INDEX IF NOT EXISTS idx_tcc_commit ON timeline_card_commits (commit_id);

CREATE TABLE IF NOT EXISTS timeline_card_jira_issues (
  card_id    TEXT NOT NULL REFERENCES timeline_cards(id) ON DELETE CASCADE,
  issue_key  TEXT NOT NULL REFERENCES jira_issues(issue_key) ON DELETE CASCADE,
  PRIMARY KEY (card_id, issue_key)
);

CREATE INDEX IF NOT EXISTS idx_tcj_issue ON timeline_card_jira_issues (issue_key);

CREATE TABLE IF NOT EXISTS timeline_card_repos (
  card_id       TEXT NOT NULL REFERENCES timeline_cards(id) ON DELETE CASCADE,
  repo_path     TEXT NOT NULL,
  repo_display  TEXT NOT NULL,
  PRIMARY KEY (card_id, repo_path)
);

CREATE INDEX IF NOT EXISTS idx_tcr_repo ON timeline_card_repos (repo_path, card_id);

-- 中英文全文搜尋索引（trigram tokenizer 原生支援繁體中文子字串與英文搜尋）
CREATE VIRTUAL TABLE IF NOT EXISTS timeline_cards_fts USING fts5(
  card_id UNINDEXED,
  title_zh,
  title_en,
  changes_text,
  impact_zh,
  impact_en,
  tags_text,                                   -- 存放 jiraKeys、repo_display、author 等搜尋關鍵字
  tokenize = 'trigram'
);

-- ============================================================
-- 3. 互動與維運層（Sticky Board, Comments & Ops）
-- ============================================================

CREATE TABLE IF NOT EXISTS sticky_notes (
  id                  TEXT PRIMARY KEY,        -- UUID / ULID
  author              TEXT NOT NULL,
  title               TEXT NOT NULL DEFAULT '',
  content             TEXT NOT NULL,
  color               TEXT NOT NULL DEFAULT 'yellow'
                        CHECK (color IN ('yellow', 'blue', 'green', 'rose')),
  pinned_to_timeline  INTEGER NOT NULL DEFAULT 1 CHECK (pinned_to_timeline IN (0, 1)),
  day_key             TEXT NOT NULL,           -- 'YYYY-MM-DD'
  created_at          TEXT NOT NULL,
  updated_at          TEXT NOT NULL,
  deleted_at          TEXT                     -- 軟刪除時間戳
);

CREATE INDEX IF NOT EXISTS idx_sticky_timeline
  ON sticky_notes (deleted_at, pinned_to_timeline, day_key DESC);

CREATE TABLE IF NOT EXISTS card_comments (
  id           TEXT PRIMARY KEY,
  target_type  TEXT NOT NULL CHECK (target_type IN ('timeline_card', 'sticky_note')),
  target_id    TEXT NOT NULL,
  author       TEXT NOT NULL,
  content      TEXT NOT NULL,
  created_at   TEXT NOT NULL,
  deleted_at   TEXT
);

CREATE INDEX IF NOT EXISTS idx_comments_target
  ON card_comments (target_type, target_id, deleted_at, created_at);

CREATE TABLE IF NOT EXISTS sync_runs (
  id             TEXT PRIMARY KEY,
  mode           TEXT NOT NULL CHECK (mode IN ('cron', 'startup', 'backfill', 'manual')),
  status         TEXT NOT NULL CHECK (status IN ('running', 'success', 'partial', 'failed')),
  range_from     TEXT,
  range_to       TEXT,
  started_at     TEXT NOT NULL,
  heartbeat_at   TEXT NOT NULL,
  finished_at    TEXT,
  stats_json     TEXT NOT NULL DEFAULT '{}',   -- commitsFetched, jiraFetched, daysRecomputed, llmCalls, fallbackDays
  error_message  TEXT
);

CREATE INDEX IF NOT EXISTS idx_sync_runs_status_started
  ON sync_runs (status, started_at DESC);
```

### 4.4 關鍵資料一致性與防呆設計

這 4 個實戰細節決定了系統長期跑在生產環境會不會出亂子：

1. **卡片重算（Re-synthesis）不弄斷團隊留言**：
   - 當同一天下午又合進新的 commit 導致 `input_hash` 變動、LLM 重新生成該日卡片時，若暴力 `DELETE + INSERT` 換新 ID，`card_comments` 就會變成孤兒資料。
   - **解法**：針對每張產出卡片決定穩定的 `group_key`（`jira_linked` 使用排序後的 `jiraKeys` 組合，例如 `2026-12-07:jira:PAY-412`；`direct_gitlab` 使用 `2026-12-07:direct:<primary_repo>`）。在同一筆 SQLite Transaction 內更新當天卡片時，先比對 `group_key`（若沒有完全相同則 fallback 比對重疊的 `jira_keys` / `commit_ids`）**複用原 `card_id` 更新內容**；真的不再出現的舊卡則將 `status` 設為 `'archived'`（若該卡無任何留言才可選擇清理），確保歷史討論永遠可追溯。
2. **主線合入時間錨點（`effective_at`）**：
   - 工程師常在兩週前寫好 commit，今天才透過 MR 合入 `main`。因此歸類 `day_key` 時一律使用 `effective_at = COALESCE(mr.merged_at, commit.committed_at)` 並轉換為 `config.yaml` 設定的時區，確保時間軸反映的是「**何時進入主線交付**」，而不是寫扣當天的歷史時間。
3. **Repo 篩選與統計看板完全走索引**：
   - 不靠 `LIKE '%repo%'` 掃描 JSON 字串。卡片寫入時同步維護 `timeline_card_repos`、`timeline_card_commits` 與 `timeline_card_jira_issues` 三張關聯表，讓時間軸查詢、Repo 篩選與 Bento 統計數字都能純走索引完成（單次頁面查詢目標 `< 10ms`）。
4. **FTS5 中文 Trigram 索引由應用層交易維護**：
   - 不使用複雜且難除錯的多表 SQLite Trigger。所有卡片的新增、更新與封存（`archived` 時從 FTS 移除），皆在 `TimelineRepository.replaceDayCards()` 的同一個 `db.transaction()` 內同步更新 `timeline_cards_fts`，保證主表與全文索引 100% 原子一致；並內建一支可重跑的 `rebuildFtsIndex()` 工具方法供維運修復使用。

---

## 5. 核心引擎實作細節（Sync、`node-cron` 與 LLM Gateway）

### 5.1 `node-cron` 生命週期與防踩坑設計

在 Next.js 中直接跑進程內排程，實務上有 **4 個經典地雷**（HMR 重複註冊、並發重疊、Pod OOMKill 後僵死鎖、關機中斷 WAL），系統按以下設計一次根治：

1. **單例註冊（`src/instrumentation.ts`）**：
   - 僅在 `process.env.NEXT_RUNTIME === 'nodejs'` 時初始化（排除 Edge runtime 與 `next build` 階段，可檢查 `process.env.NEXT_PHASE !== 'phase-production-build'`）。
   - 將排程器狀態與執行鎖掛載於 `globalThis.__itstoryScheduler`，開發模式 HMR 熱重載時先停止舊 task 再重新綁定，避免同一支 cron 被註冊 N 次。
2. **雙層同步鎖與 Stale-Lock 自動恢復**：
   - **第一層（In-Memory Mutex）**：同一進程內有 `cron`、`runOnStartup` 或 `/api/internal/sync` 同時觸發時，若已有任務執行中，非 Backfill 請求直接返回 `skipped (already running)`。
   - **第二層（DB Stale-Lock Recovery）**：任務開始前先檢查 `sync_runs` 是否存在 `status = 'running'` 的紀錄；若前一次 Pod 遭到 OOMKill 強制終止而留下殘留 `running` 狀態，只要距離 `heartbeat_at` 超過 `staleLockMinutes`（預設 30 分鐘），自動將該筆標記為 `failed (stale lock recovered)` 後繼續執行。執行期間每處理完一個階段更新一次 `heartbeat_at`。
3. **不阻塞 Web Event Loop**：
   - `better-sqlite3` 是同步驅動，不能開一筆包住上千筆寫入的長 Transaction。資料寫入一律拆成 **每個 Repo 或每個 `day_key` 一筆小 Transaction**（耗時控制在數毫秒內），且外部 HTTP 請求透過有限並發（如 `maxConcurrency: 4`）搭配非同步事件迴圈執行，確保同步期間網頁瀏覽依然流暢。
4. **優雅停機（Graceful Shutdown）**：
   - 監聽 `SIGTERM` 與 `SIGINT`：停止接收新排程 → 等待進行中的 Sync 安全結束目前正在寫入的 Transaction（設超時保護，例如 40 秒）→ 執行 `PRAGMA wal_checkpoint(TRUNCATE)` → 關閉 SQLite 連線 → 正常退出進程（`process.exit(0)`）。

### 5.2 資料拉取、去重與容錯策略

- **重疊時間窗（Overlap Lookback Window）**：
  - 每次增量拉取 GitLab commits 時，起點時間取 `sync_cursors.last_synced_at - overlapMinutes`（預設往回重疊 2 小時），搭配 `(repo_path, sha)` 冪等 `UPSERT`，徹底避免 API pagination 時序差、時鐘微偏或晚到的 MR 關聯造成漏單。
- **雜訊過濾（Noise Filtering）**：
  - 依 `config.yaml` 的 `ignoreCommitAuthors` 與 `ignoreCommitTitleRegex` 標記 `is_ignored = 1`（仍留存於 `gitlab_commits` 便於審計，但不進入 LLM 歸納組，也不算進時間軸卡片）。
- **GitLab MR 與 Jira 跨專案補抓**：
  - 拉取 commit 後呼叫 GitLab `GET /projects/:id/repository/commits/:sha/merge_requests`（依 `repo_path` + `sha` 快取於記憶體與 DB，同一 MR 多個 commit 不重複打 API）取得 `mr_iid`、`title`、`description`、`merged_at`、`web_url`。
  - 從 commit title/message 與 MR title/description 以正則擷取所有 Jira Key；先批次查詢 JQL，對不在 JQL 結果內但被 commit 提到的跨專案 Key，主動補打 `GET /rest/api/2/issue/:key`。若該 Key 回傳 `403/404`（權限不足或單號打錯），不中斷整體同步，改以佔位摘要記錄並由 LLM 降級為 commit 脈絡歸納。
- **外部 API 韌性**：
  - 所有 HTTP 請求皆帶 `AbortSignal.timeout(httpTimeoutMs)`。
  - 遇到 `429 Too Many Requests` 或 `5xx` 採指數退避重試（Exponential Backoff + Full Jitter，最多 3 次；優先尊重 `Retry-After` Header）。
  - 單一 Repo 暫時失敗時記錄錯誤並標記該次 `sync_runs` 為 `'partial'`，其餘 Repo 照常同步，不因單點故障拖垮全團隊時間軸。

### 5.3 LLM Gateway 歸納契約、防幻覺與降級自癒

1. **Canonical `input_hash` 計算**：
   - 對某個 `(day_key, card_type)` 的所有有效輸入（排序後的 `commit.id`、`commit.message`、`mr.title`、`mr.description`、`jira.issue_key`、`jira.summary`、`jira.description`、`jira.status`）連同 `llm.promptVersion` 序列化為 Canonical JSON 後計算 **SHA-256**。
   - 若 `day_digest_state` 已存在相同 `input_hash` **且** `synthesis_mode === 'llm'`，直接跳過呼叫 LLM。
   - 若前一次為 `synthesis_mode === 'fallback'`（當時 LLM Gateway 異常），即使 `input_hash` 沒變，下次排程仍會**自動重試補算並自癒覆蓋為 LLM 版本**。
2. **Token Budget 保護**：
   - 送給 LLM 前對單筆 `jira.description` 與 `commit.message` 做長度上限裁切（例如各截斷至 1,200 字元、去除 stack trace 與自動產生之 lockfile 雜訊），單日若超過 `maxCommitsPerBatch` 則先依 Repo / Jira Key 分組再送出摘要，避免超過 Gateway Context Window。
3. **LLM Gateway 雙語輸出契約（Structured JSON）**：
   - 使用 `response_format: { type: "json_object" }`，並要求一次產出繁體中文（`zh`）與英文（`en`）：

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

4. **輸出驗證、防幻覺過濾與降級保護**：
   - **Schema 驗證與修復重試**：使用 `zod` 驗證回傳 JSON 與 `impactCategory` 枚舉；若格式有誤最多重試 1 次。
   - **白名單防幻覺（Anti-Hallucination Guard）**：後端會將 LLM 回傳的 `jiraKeys` 與 `commitShas` 與當日實際送入的輸入集合做交集比對，**無條件剔除任何不存在於真實資料中的 Key 或 SHA**，並透過真實 Repo 關聯重建 `timeline_card_repos`，確保原始依據抽屜 100% 準確可溯源。
   - **Rule-Based Fallback**：若 LLM Gateway 逾時、斷線或重試仍失敗，自動產出結構化規則摘要（依 Jira Issue 或 Repo 聚合原始標題、保留所有 Commit/MR/Jira 連結），將 `synthesis_mode` 標為 `'fallback'`，保證時間軸不斷鏈。

---

## 6. API 契約與安全性設計

### 6.1 REST API 端點規劃

| 分類 | Method & Path | 用途與關鍵參數 |
| :--- | :--- | :--- |
| **公開唯讀** | `GET /api/timeline` | 查詢時間軸與統計數據；支援 `range` (`week`\|`month`\|`year`)、`type` (`all`\|`jira_linked`\|`direct_gitlab`\|`sticky_note`)、`repo`、`q`（FTS5 搜尋） |
| **公開唯讀** | `GET /api/repos` | 取得設定檔與資料庫中活躍的 Repo 清單供下拉篩選 |
| **公開唯讀** | `GET /api/sync/status` | 取得最近一次 `sync_runs` 狀態與最後更新時間（顯示於 Hero 同步指示燈） |
| **團隊協作** | `GET /api/sticky-notes` | 取得 Sticky Board 便利貼列表（未軟刪除） |
| **團隊協作** | `POST /api/sticky-notes` | 新增便利貼（`author`, `title`, `content`, `color`, `pinnedToTimeline`, `dayKey`） |
| **團隊協作** | `PATCH /api/sticky-notes/[id]` | 切換 `pinnedToTimeline` 或調整釘選日期 |
| **團隊協作** | `DELETE /api/sticky-notes/[id]` | 軟刪除便利貼（若設定 `ADMIN_PIN` 需帶 `X-Admin-Pin` Header） |
| **團隊協作** | `POST /api/comments` | 於指定卡片或便利貼新增單卡註記（`targetType`, `targetId`, `author`, `content`） |
| **團隊協作** | `DELETE /api/comments/[id]` | 軟刪除註記（若設定 `ADMIN_PIN` 需帶 `X-Admin-Pin` Header） |
| **維運內部** | `GET /api/healthz` | Liveness Probe：僅確認 Node 進程與事件迴圈存活（`200 OK`） |
| **維運內部** | `GET /api/readyz` | Readiness Probe：確認 SQLite `SELECT 1` 與 `config.yaml` 就緒 |
| **維運內部** | `POST /api/internal/sync` | 手動觸發增量同步或 Backfill（`?mode=backfill&days=30`，需 `INTERNAL_API_TOKEN`） |
| **維運內部** | `POST /api/internal/backup` | 立即觸發 SQLite Online Backup（需 `INTERNAL_API_TOKEN`） |

### 6.2 安全性、可觀測性與企業內網適配

- **輸入驗證與 Payload 上限**：所有寫入端點一律使用 `zod` 驗證長度與型別（例如暱稱 `<= 40` 字、註記 `<= 500` 字、便利貼 `<= 1,000` 字），React 端一律以純文字渲染禁止 `dangerouslySetInnerHTML`，杜絕 XSS。
- **防濫用與防護比較**：寫入端點掛載輕量記憶體滑動視窗 Rate Limiter（例如單一 IP 每分鐘最多 20 次寫入）；`ADMIN_PIN` 與 `INTERNAL_API_TOKEN` 統一使用 `crypto.timingSafeEqual` 比對，避免時序攻擊。
- **結構化日誌與機密遮罩（Log Redaction）**：使用 `pino` 輸出 JSON 格式日誌至 `stdout`/`stderr`（方便 K8s 日誌收集），並在 logger redact 清單強制遮罩 `PRIVATE-TOKEN`、`Authorization`、`api-key`、`JIRA_PAT`、`GITLAB_PAT`、`LLM_API_KEY`、`ADMIN_PIN`，確保 Token 永遠不會出現在容器日誌中。
- **企業自簽憑證（Private CA）**：透過環境變數 `NODE_EXTRA_CA_CERTS` 掛載公司內部 Root CA，以原生 TLS 驗證連線自架 Jira / GitLab / LLM Gateway，嚴禁使用 `NODE_TLS_REJECT_UNAUTHORIZED=0`。

---

## 7. UI / UX 視覺設計規範（Apple HIG 風格）

> 實際排版與互動感受請開啟 [design-preview.html](./design-preview.html) 檢視。

### 7.1 字型與色彩系統
- **字型堆疊**：`-apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", "PingFang TC", sans-serif`；Jira Key 與 Commit SHA 統一使用 `"SF Mono", ui-monospace, monospace`。
- **淺色模式（預設）**：畫布 `#F5F5F7`、卡片 `#FFFFFF`（`18px` 圓角＋極細邊框 `rgba(0,0,0,0.07)`）、主文字 `#1D1D1F`、次文字 `#6E6E73`、頂部毛玻璃導覽列 `backdrop-filter: saturate(180%) blur(20px)`。
- **深色模式**：畫布 `#000000`、卡片 `#1C1C1E`、次表面 `#2C2C2E`、主文字 `#F5F5F7`、次文字 `#98989D`。

### 7.2 中央主軸滾動動效、三類型 Card 與 Sticky 抽屜設計
- **中央時間主軸**：桌面版（`>= 860px`）採 `1fr | 64px | 1fr` 對稱三欄網格，中央主軸帶一條隨滑鼠滾動即時伸長的漸層進度光束；每張卡片進入視窗時由中央節點延伸水平分支線並向左右兩側彈出顯示（`IntersectionObserver` + `cubic-bezier(0.22, 1, 0.36, 1)`）。
- **右下角浮動 Sticky Board**：不破壞時間軸對稱感，點擊後從右側滑出毛玻璃抽屜，可發佈彩色便利貼並自由切換是否釘選至時間軸。

| 視覺維度 | Type A：Jira 關聯變更卡 (`jira_linked`) | Type B：GitLab 直接變更卡 (`direct_gitlab`) | Type C：團隊便利貼卡 (`sticky_note`) |
| :--- | :--- | :--- | :--- |
| **頂部漸層線與主軸節點** | Apple System Blue (`#0071E3` → `#30B0C7`) | Apple Indigo (`#5856D6` → `#AF52DE`) | Apple Amber (`#FF9500` → `#FFCC00`) |
| **卡片底色與徽章** | 純白卡片 ＋ `Jira 關聯變更` 藍底徽章 | 純白卡片 ＋ `GitLab 直接變更` 紫底徽章 | Apple Notes 暖黃紙張 (`#FFFBEB` / `#2B2413`) ＋ `團隊便利貼` 橘底徽章 |
| **核心標籤區** | 可點擊的 `Jira Key` + 狀態（如 `PAY-412 · Done`） | `Repo 名稱 · main` 分支徽章 | 釘選日期標籤（如 `2026-12-07`） |
| **互動區塊** | 變更條列 ＋ 效益區塊 ＋「原始依據抽屜」＋「單卡註記」 | 變更條列 ＋ 效益區塊 ＋「原始依據抽屜」＋「單卡註記」 | 便利貼標題與內文 ＋「單卡註記」 |

---

## 8. 部署設計：Docker Image Build 與 Helm Chart Deployment

### 8.1 Multi-Stage Dockerfile 設計規範

- **選用 `node:22-slim`（Debian glibc）而非 `alpine`**：`better-sqlite3` 為 C++ native addon，在 Debian glibc 下穩定度與預編譯相容性最佳，且企業 CA 憑證鏈配置更單純。
- **Next.js `output: 'standalone'` + Bundled CLI**：在 `builder` 階段同步用 `tsup`/`esbuild` 將 `src/cli/*.ts` 打包成 `dist/cli/*.mjs`，使最終 `runner` image 不需要攜帶 `typescript`、`tsx` 或完整 `devDependencies`，體積控制在 ~200MB。
- **非 Root 與唯讀根檔案系統相容**：Runtime 以 `uid 1001` 執行，所有可寫資料集中於 `/data`（PVC）、`/tmp` 與 `/app/.next/cache`（`emptyDir`）。
- **跨架構提醒**：若本地開發機為 Apple Silicon（`arm64`）而目標 K8s 節點為 `amd64`，建置映像檔時務必加上 `--platform linux/amd64`。

```dockerfile
# syntax=docker/dockerfile:1.7

FROM node:22-slim AS deps
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends python3 make g++ && rm -rf /var/lib/apt/lists/*
COPY package.json package-lock.json ./
RUN npm ci

FROM node:22-slim AS builder
WORKDIR /app
ENV NEXT_TELEMETRY_DISABLED=1
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build && npm run build:cli

FROM node:22-slim AS runner
WORKDIR /app
ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=3000 \
    HOSTNAME=0.0.0.0 \
    DB_PATH=/data/itstory.db \
    CONFIG_PATH=/app/config/config.yaml

RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates tini \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --system --gid 1001 nodejs \
    && useradd --system --uid 1001 --gid nodejs nextjs \
    && mkdir -p /data /app/.next/cache /app/config \
    && chown -R nextjs:nodejs /data /app

COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
COPY --from=builder --chown=nextjs:nodejs /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/drizzle ./drizzle
COPY --from=builder --chown=nextjs:nodejs /app/dist/cli ./dist/cli
COPY --from=builder --chown=nextjs:nodejs /app/config/config.example.yaml ./config/config.yaml

USER nextjs
EXPOSE 3000
VOLUME ["/data"]

ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["node", "server.js"]
```

### 8.2 Helm Chart 目錄結構

```text
charts/itstory/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── _helpers.tpl
    ├── serviceaccount.yaml
    ├── configmap.yaml                 # 將 values.config 渲染成 /app/config/config.yaml
    ├── secret.yaml                    # 若未指定 existingSecret，依 values 建立 Secret
    ├── pvc.yaml                       # RWO Block Storage PVC 掛載於 /data
    ├── deployment.yaml                # 單副本 + Recreate + 安全上下文 + Probes
    ├── service.yaml                   # ClusterIP (port 80 -> targetPort 3000)
    └── ingress.yaml                   # 內網域名與 TLS 路由
```

### 8.3 Kubernetes 上跑 SQLite + `node-cron` 的部署鐵律

1. **強制單副本防呆（`replicaCount = 1`）**：
   - 在 `deployment.yaml` 頂部加入 Helm 斷言保護，避免誤設多副本導致 RWO PVC 掛載死鎖或排程重複執行：
   ```yaml
   {{- if gt (int .Values.replicaCount) 1 }}
   {{- fail "itstory uses embedded SQLite with node-cron; replicaCount must be 1." }}
   {{- end }}
   ```
2. **更新策略必須為 `strategy.type: Recreate`**：
   - 絕對不可用 `RollingUpdate`。`Recreate` 會先將舊 Pod 優雅關閉（釋放 RWO Volume 與 SQLite 檔案鎖）後再啟動新 Pod，避免新 Pod 卡在 `ContainerCreating` 報 `Multi-Attach error`。
3. **優雅關機寬限（`terminationGracePeriodSeconds: 60`）**：
   - 搭配應用程式的 `SIGTERM` handler，確保進行中的 LLM 歸納或 DB Transaction 收尾並完成 `wal_checkpoint(TRUNCATE)` 後才由 kubelet 回收。
4. **儲存類別限制（RWO Block Storage Only）**：
   - `accessModes: ["ReadWriteOnce"]`，且必須使用底層為區塊儲存的 StorageClass（如 AWS EBS、GCP PD、Ceph RBD、Longhorn、vSphere CSI）。**嚴禁使用 NFS / EFS / CephFS 等網路檔案系統**，否則高機率因 POSIX file lock 行為差異導致 SQLite 損毀。
5. **SecurityContext 與 Volume 掛載**：
   - 設定 `runAsNonRoot: true`、`runAsUser: 1001`、`fsGroup: 1001`、`readOnlyRootFilesystem: true`、`allowPrivilegeEscalation: false`、`capabilities.drop: ["ALL"]`。
   - 掛載清單：`/data`（PVC）、`/app/config/config.yaml`（ConfigMap `subPath`）、`/tmp` 與 `/app/.next/cache`（`emptyDir`）、選配 `/etc/ssl/certs/company-ca.crt`（`extraCaCert.existingConfigMap`）。
6. **Health Probes 與設定自動滾動**：
   - `startupProbe`：`GET /api/healthz`（給予冷啟動與初次 Drizzle migration 緩衝時間）。
   - `livenessProbe`：`GET /api/healthz`。
   - `readinessProbe`：`GET /api/readyz`（驗證 SQLite 可讀寫與 `config.yaml` 解析正常）。
   - `deployment.yaml` 的 Pod Template Annotation 加上 `checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}`，確保修改 `config.yaml` 時自動觸發重啟生效。
7. **機密管理規範**：
   - `values.yaml` 支援 `secrets.existingSecret`，正式環境強烈建議搭配 External Secrets Operator / Vault / SealedSecrets 注入，避免將 PAT 與 LLM Key 提交進 Git。

### 8.4 `values.yaml` 核心介面設計

```yaml
replicaCount: 1

image:
  repository: itstory
  tag: "0.1.0"
  pullPolicy: IfNotPresent

serviceAccount:
  create: true
  name: ""

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  className: nginx
  annotations: {}
  hosts:
    - host: itstory.internal.company.com
      paths:
        - path: /
          pathType: Prefix
  tls: []

persistence:
  enabled: true
  storageClass: ""                     # 填入叢集的 Block RWO StorageClass（不可使用 NFS）
  accessMode: ReadWriteOnce
  size: 10Gi

extraCaCert:
  enabled: false
  existingConfigMap: ""                # 含公司 Root CA 憑證的 ConfigMap 名稱
  key: "ca.crt"

secrets:
  existingSecret: ""                   # 若已預先建立 K8s Secret，填入名稱；否則使用下方 key（僅限測試）
  values:
    JIRA_BASE_URL: ""
    JIRA_PAT: ""
    GITLAB_BASE_URL: ""
    GITLAB_PAT: ""
    LLM_GATEWAY_URL: ""
    LLM_API_KEY: ""
    LLM_AUTH_HEADER: "Authorization"
    INTERNAL_API_TOKEN: ""
    ADMIN_PIN: ""

config:
  app:
    timezone: "Asia/Taipei"
    defaultRange: "week"
  sync:
    cron: "*/30 * * * *"
    runOnStartup: true
    overlapMinutes: 120
    initialBackfillDays: 30
    staleLockMinutes: 30
  jira:
    jql: "updated >= -7d ORDER BY updated DESC"
    keyRegex: "\\b([A-Z][A-Z0-9]+-\\d+)\\b"
    includeStandaloneIssues: false
  gitlab:
    defaultBranch: "main"
    repos: []
  llm:
    model: "gpt-4o-mini"
    promptVersion: "v1"
    temperature: 0.2
  backup:
    enabled: true
    cron: "15 3 * * *"
    dir: "/data/backups"
    retentionDays: 14

resources:
  requests:
    cpu: 200m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```

### 8.5 SQLite 備份、Backfill 與維運 Runbook

- **自動化 Online Backup**：`node-cron` 每日執行 `better-sqlite3` 的 `.backup('/data/backups/itstory-YYYY-MM-DD.db')`（線上熱備份，不鎖讀取），成功後依 `retentionDays` 清理舊檔。
- **手動觸發歷史回溯（Backfill）**：
  - 方式 A（CLI）：`kubectl exec -it deploy/itstory -- node dist/cli/backfill.mjs --days 90`
  - 方式 B（內部 API）：透過 cluster 內或 `port-forward` 呼叫 `POST /api/internal/sync?mode=backfill&days=90`（帶 `Authorization: Bearer $INTERNAL_API_TOKEN`）。
- **資料庫還原流程**：
  1. 先將 Deployment 縮為 0 確保無進程持有檔案鎖：`kubectl scale deploy/itstory --replicas=0`
  2. 掛載 PVC 的救援 Pod 將備份檔覆蓋回 `/data/itstory.db`（並刪除殘留的 `-wal` 與 `-shm` 檔）。
  3. 恢復為 1 副本：`kubectl scale deploy/itstory --replicas=1`。

---

## 9. 分階段實作計畫與驗收標準

1. **Phase 1 — 專案骨架、設定與 SQLite 資料層**：
   - 建立 Next.js + TypeScript + Tailwind + Drizzle ORM 專案骨架。
   - 實作 `config.yaml` / `.env` Zod Fail-Fast 載入器、`PRAGMA` 初始化、第 4 節完整 DDL Migration 與 Repositories。
   - **驗收**：單元測試驗證 Migration、Transaction 複用原 `card_id`（留言不遺失）與 FTS5 中文 `trigram` 搜尋命中。
2. **Phase 2 — Sync 引擎、`node-cron` 與 LLM Gateway**：
   - 實作 Jira v2（PAT）與 GitLab v4（PAT）Connector（含 Timeout、Backoff 與 MR 批次快取）。
   - 實作主線 `effective_at` 分流、SHA-256 `input_hash` 去重、LLM 雙語 JSON 驗證＋白名單防幻覺＋Fallback 自動補算自癒。
   - 實作 `instrumentation.ts` 單例 `node-cron`、雙層鎖（Mutex + Stale-Lock 回收）與 `SIGTERM` 優雅停機。
   - **驗收**：模擬 Gateway 異常切換 Fallback 並於下次排程自癒、模擬 Stale-Lock 回收測試與 `SIGTERM` WAL checkpoint 測試。
3. **Phase 3 — Apple HIG 時間軸前端與團隊便利貼牆**：
   - 依 [design-preview.html](./design-preview.html) 實作對稱中央光束時間軸、Range 下拉選單、分段篩選器、Repo 篩選與搜尋、原始依據抽屜、Sticky Board 抽屜與單卡註記（含 `ADMIN_PIN` 保護）。
   - **驗收**：深淺色模式、中英文切換、行動版單欄 RWD 響應式測試，以及 API 輸入驗證與 Rate Limit 測試。
4. **Phase 4 — Docker Image、Helm Chart 與整合驗證**：
   - 補齊 Multi-Stage `Dockerfile`、打包 `dist/cli/*.mjs` 與 `charts/itstory/` Helm Chart。
   - **驗收**：`helm lint` 與 `helm template` 驗證通過（包含 `replicaCount > 1` fail guard 與 `readOnlyRootFilesystem` 掛載驗證）、本地容器以 `readOnly` 根目錄啟動並完成真實 PAT 連線回溯測試。

---

## 10. 待確認事項（Open Questions）

在進入程式碼實作前，目前僅剩以下 **4 個產品與連線細節** 需最終確認（資料庫 **SQLite** 與排程 **`node-cron`** 均已定案）：

1. **沒有 Commit 的「純 Jira 狀態異動」**：如果某一天只有人在 Jira 把單據改狀態（例如從 `In Progress` 改為 `Won't Do` 或純企劃討論），但當天沒有任何 GitLab `main` commit，預設透過 `jira.includeStandaloneIssues: false` **不顯示在程式碼變更時間軸**，是否符合你的預期？
2. **單日有多個獨立變更時的卡片顆粒度**：同一天如果同時修了一個 bug 又上了一個新功能（不同 Jira 單或不同 Repo），目前設計是「**一天底下拆成多張主題 Card**」，這樣每張卡的變更與效益會最聚焦；還是你偏好固定合併為「一天一張大卡」？
3. **LLM Gateway 的認證標頭與模型名稱**：你們公司的 LLM Gateway 是標準 OpenAI `Authorization: Bearer <token>` 嗎？還是自訂 Header（例如 `api-key` 或 `X-API-Key`）？另外是否已確定使用的 Model 名稱？
4. **歷史回溯（Backfill）天數**：首次啟用時希望往回抓幾天（例如 `30 天` 或 `90 天`）來產生初始大紀元時間軸？
