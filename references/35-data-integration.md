# 接 GSC／GA4／CMS — 讓教練直接讀數據

## 教練的預設做法

預設用公開資料與用戶自行選取的數字或截圖。用戶明確要求接 GSC、GA4 或 CMS 並指定資源及查詢範圍後，再提供手動設定說明或使用既有的唯讀連線。

用戶明確要求接 GSC 時，建議的接法是一把唯讀的服務帳戶金鑰加上 skill 內建的本機工具：同一次設定同時接通瀏覽器面板與教練的讀數指令，逐步帶法、錯誤對照與安全規則 → `references/65-gsc-api-setup.md`；面板怎麼讀 → `references/59-gsc-dashboard.md`。

接 MCP／API 之後，我可以直接讀：
- GSC：查詢報告、頁面表現、Coverage／Indexing 狀態
- GA4：流量、來源、行為、轉換
- CMS：文章內容、分類、tag、媒體

---

## 什麼是 MCP

MCP（Model Context Protocol）是讓 AI 能呼叫外部工具／資料來源的協議。不同執行環境（Codex、Claude Code、桌面 app、公司內部 agent）支援方式不同；要先確認目前環境能不能安裝或呼叫對應 connector。

用戶明確要求設定方式時，依該環境的官方文件提供手動步驟。憑證由用戶自行配置。

如果用戶使用 Claude Code，可參考：https://docs.claude.com/en/docs/claude-code/mcp；如果使用 Codex 或其他環境，改查該環境的 connector / MCP 文件。

---

## Google Search Console（GSC）

經用戶明確授權後走 `references/65-gsc-api-setup.md`（Search Console API＋服務帳戶＋`assets/gsc-tools/gsc.mjs`），一輪帶一步。執行環境已有可用的 GSC MCP／connector 時也可以直接用，但仍要做 65 號檔的「接通的定義」：同一資源、同一段日期，和學員在 GSC 介面看到的數字對得起來。

---

## Google Analytics 4（GA4）

### 路徑 A：GA4 MCP
用戶明確要求並指定資源時，可使用環境中已有的唯讀 GA4 connector。

### 路徑 B：GA4 Data API
1. Google Cloud Console 啟用 Google Analytics Data API
2. 建立 service account，加到 GA4 property 的權限
3. 用 API 讀資料

**完整逐步（含每步「完成長什麼樣」、驗證查詢、錯誤對照表）→ `references/51-ga4-api-connection.md`**

API 文件：https://developers.google.com/analytics/devguides/reporting/data/v1

---

## CMS

### WordPress
- 請用戶從 WordPress 選取要判讀的文章或分類。若已配置唯讀 connector，依用戶授權的範圍讀取。

### Shopify
- 請用戶提供選取的資料，或使用已配置且限於所需讀取範圍的 connector。

### Webflow／Wix／Squarespace
- 大多沒有開放公開 API，只能用截圖／匯出資料

---

## 安全提醒

- 不要把 API key／OAuth token 直接貼到對話 — 設成環境變數或 MCP server 的設定檔
- 客戶網站要先確認你有授權再接資料來源
- 接完之後抓的資料會留在這個對話的 context，結束前自己評估要不要清

---

## 我能幫的範圍

✅ 我能：
- 教你怎麼設定 MCP／API
- 接好之後幫你解讀數據
- 比對「沒接時截圖能看到的」 vs 「接了之後能拉到的」差異

🚫 我不會：
- 替你申請 Google Cloud 帳號
- 替你產生 OAuth credentials
- 替你管理 API key 安全

---

## 從哪個開始接

只想接一個 → **從 GSC 開始**。它對 SEO 陪跑的價值最高（查詢、排名、CTR、Coverage 都在這）。

用戶另外要求接 **GA4** 時，依 `references/51-ga4-api-connection.md` 提供手動設定。

流程：
1. 先確認用戶已經完成基礎檢查，且真的需要真實數據
2. 用戶決定要接 GSC
3. 我問目前環境（使用 Codex / Claude Code / 其他 agent？Mac / Windows？已有 GCP 帳號嗎？）
4. 依 `references/65-gsc-api-setup.md` 一輪帶一步
5. 用戶測試我能不能讀到資料
6. 開始用
