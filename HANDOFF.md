# 卡衛 CardWay（repo：56webb/card-liff，已暫停）：給 Google Antigravity（AGY）的交接檔

> 產生日期：2026-12-09（台北時間）　產生者：L（程式開發）　分支：`handoff/to-agy`
> 本檔所有「現況」都來自 repo 本身（git／gh）或標明的來源；沒驗證的地方都有寫「未驗證」。
> 本檔不含任何密碼、token、金鑰、驗證碼或個人資料。

## 通用鐵則（全部專案都適用）

- **上線中的網站一律開分支＋PR**。不合併、不部署、不動 `main`、不改寫 git 歷史（不 force push、不 rebase 已推送的 commit）。
- **正式部署、花錢（網域、付費方案）、刪資料或刪 repo、申請帳號、把 repo 改成公開**：都要 RY 本人明確同意，沒同意就停下來問。
- **不把密碼、token、API key、驗證碼、cookie、session、個人資料（電話、住址、Email、證件）放進任何檔案或 commit**。環境變數只寫名稱。
- **所有數字和事實都要有來源**；查不到就寫「查不到」，不要猜。
- 全部用**繁體中文（台灣用語）**回覆；先講結論，再用白話解釋。
- RY 是新手，平常自己在 Cursor 寫程式。你的角色是**帶路**：說明每一步做什麼、為什麼，給可以直接貼進 Cursor 的指令，並幫忙檢查程式碼。RY 明確交代時才直接動手，做完要在 README 寫清楚步驟，方便他學。
- 打包範本資料庫是私人的，**不可以放進任何公開 repo**。

## 1. 現況與已完成項目（附證據）

**先講結論：CardWay 目前暫停。程式在 `56webb/card-liff`，最後一個 commit 是 2026-02-12。** 另外還有 `56webb/cardlimit`（只有一個靜態頁，見該 repo）和已封存的 `cardwaylifflogin`（不處理）。

| 項目 | 內容 | 證據 |
|---|---|---|
| 內容 | LINE LIFF 前端（GitHub Pages `https://56webb.github.io/card-liff/`）、Google Apps Script 後端（`gas/`）、Python ETL（`python_tools/`）、RAG 管理面板（`rag-admin/`，Vite）、`db/chat_logs.sql` | `git ls-files`（54 個檔案） |
| 最後 commit | `6a5b564` 「新增匯鑽卡『啟動回饋翻倍』選項」（2026-02-12） | `git log` |
| 測試 | 有 `gas/test.js`（GAS 內手動執行）；**沒有自動化測試，本次未執行** | `git ls-files` |
| 狀態 | 暫停（RY 的決定，由 L 轉述） | — |

## 2. 檔案地圖與架構決策

```
card-liff/
├─ gas/            Apps Script：LINE webhook、卡片資料庫、Flex 訊息、聊天紀錄、限流、黑名單、蝦皮廣告、Gemini 問答
├─ src/            card-logic.js、chatLogger.js、rateLimiter.js（與 gas/ 內容重複，要確認哪份是正本）
├─ line-liff*/     LIFF 前端
├─ python_tools/   etl.py（uv 專案）
├─ rag-admin/      Gemini File Search 知識庫管理面板（金鑰由使用者在瀏覽器輸入，存 localStorage）
└─ db/chat_logs.sql   Supabase 聊天紀錄表
```
**架構決策**：LINE Bot 後端用 Google Apps Script；所有祕密放 Script Properties；使用者卡片設定存 Supabase；Gemini 做問答與 RAG。

## 3. 未完成項目、已知 bug、失敗過的方法

- 專案暫停，沒有進行中的待辦。
- **整理債**：`gas/` 內有檔名帶「的副本」的重複檔；`dangling_blobs.txt`、`debug_gas.html` 是除錯殘留；`src/` 與 `gas/` 內容重複。
- 本次只用字串比對掃過（金鑰樣式、`Bearer`），**沒有找到寫死的金鑰，但這不能保證完全乾淨**；repo 是公開的，重啟前建議完整掃一次（例如 gitleaks）。
- 失敗過的方法：repo 沒有記錄。

## 4. 環境依賴與需要 RY 登入或授權的服務

| 服務 | 用途 | 誰登入 |
|---|---|---|
| LINE Official Account Manager／LINE Developers | 卡衛 Bot 與 LIFF | RY（用 LINE 帳號登入） |
| Google Apps Script | 後端與 Script Properties | RY |
| Supabase | 聊天紀錄與使用者設定 | RY |
| Google AI（Gemini） | 問答與 RAG | RY |
| GitHub Pages | LIFF 前端 | RY |

屬性名稱見 `.env.example`。

## 5. 給 AGY 的任務卡

### 任務卡 1：重啟前的安全與整理盤點

| 欄位 | 內容 |
|---|---|
| 目標 | 在 RY 決定重啟前，產出風險與整理清單。 |
| 背景 | 專案暫停，repo 公開，有重複與殘留檔。 |
| 限制 | 只讀；不刪檔、不改設定；不動 LINE 或 Apps Script 後台。 |
| 交付物 | `docs/REVIVE-CHECK.md`（新分支 PR）。 |
| 驗證方式 | 附掃描指令與輸出；每個風險對應檔案路徑。 |

## 6. 可直接貼進 AGY 的啟動提示詞

```text
你是 RY 的程式開發夥伴。RY 是新手，用繁體中文（台灣用語）溝通，先講結論再用白話解釋。
你現在接手 GitHub repo 56webb/card-liff。請先完整讀 HANDOFF.md（在分支 handoff/to-agy），再開始。

鐵則：
1. 一律開新分支＋PR，不合併、不部署、不動 main、不改寫 git 歷史。
2. 正式部署、花錢、刪資料、申請帳號、公開 repo，都要 RY 本人明確同意才能做。
3. 不要把任何密碼、token、API key、驗證碼、cookie、個人資料寫進檔案或 commit；環境變數只寫名稱。
4. 所有數字和事實都要附來源，查不到就說查不到。
5. 做完要給證據（測試結果、commit hash 或 PR 連結）。
補充：CardWay 目前暫停，沒有 RY 指示不要改任何東西；LINE、Apps Script 後台只有 RY 能操作。
第一步：只做唯讀檢查（git status、npm 指令不改檔），用三句話回報你理解的現況與你打算先做的事，等 RY 說可以再動手。
```
