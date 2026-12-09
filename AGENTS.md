# line-check 專案入口

- 程式碼結構、責任邊界與驗證方式：先讀 `CODEBASE-STRUCTURE.md`。
- 目前唯一程式入口是 `index.html`；HTML、CSS 與 JavaScript 共置，沒有後端、資料庫、登入或 repo 內建置流程。
- 現況以 current source 為準；不得把外部網址、部署狀態或 Production 可用性視為已驗證，除非另有即時證據。
- 修改 DOM、外部連結、內嵌腳本、瀏覽器儲存、公開 URL 或權限假設時，必須同步更新 `CODEBASE-STRUCTURE.md` 對應章節。
- 未經明確授權，不對正式網址或外部服務執行具副作用的操作。

## 版本開發：模式判斷表（framework: agenote-6.1）

Session 首輪依 shared [C0031 startup](https://github.com/shps100606-creator/claude-skills/blob/cd43e0ea577dbc364427a8966aa3b26adbf48d11/AGENOTEs/agenote-startup.md) 核對 Git branch/upstream、下方版本狀態與本 repo `AGENOTEs/AGENOTE-INDEX.md` frontmatter `centers`；branch/upstream/工作入口改變時重新啟動。專項授權只執行該專項，保留既有 WN／paused／外部驗收限制。

Fast Path：已知 C/I 由 shared [capability-registry.json](https://github.com/shps100606-creator/claude-skills/blob/cd43e0ea577dbc364427a8966aa3b26adbf48d11/capability-registry.json) locator 局部讀 canonical body；未知需求先搜尋 [capabilities.md](https://github.com/shps100606-creator/claude-skills/blob/cd43e0ea577dbc364427a8966aa3b26adbf48d11/capabilities.md)，取得單一 active locator 後讀正文執行。零／多命中、locator 失效或 lifecycle 不明時 Recovery Path 查 registry／C0076；治理定義走 C0037，既有能力修改走 C0069。本檔內容／格式走 C0030。GitHub-native 可直接解析時 C0079 NO_BUNDLE；不複製 framework 正文。

| 狀態 | 直接處理方式 |
|---|---|
| sealed／無進行中版本 | 一般對話、已授權專項或既有能力維護；明確核准新版本才呼叫 C0026 |
| planning | C0026 完成 VP／WN |
| execution／repair 且有未完成任務 | C0078 依 current WN 與其必讀清單有界執行 |
| 已核准版本任務完成／ready_to_release | C0029 驗收、封版與發布；產品部署仍依專案既有授權／gate |

版本狀態以 VP frontmatter 為準；目前工作入口以 centers.primary 為準。原有人工、正式環境及部署 gate 不因框架更新解除。查文件先以 rg 定位，再 section/range read。

## 版本狀態

| 項目 | 內容 |
|---|---|
| 當前版本 | 無進行中產品版本 |
| VP／WN | 無；本次僅治理入口維護，不建立產品版本 |
| 最後更新 | 2026-12-09 |

## 區塊登記表（agent-entry-1.0）

| 區塊 | 層 | 定義權 | 欄位值維護者 |
|---|---|---|---|
| 導言 | 直接行動 | C0030 agenote-repoinit | C0030 |
| 版本開發：模式判斷表（framework: agenote-6.1） | 條件分流 | C0030 agenote-repoinit | C0030 |
| 版本狀態 | 現行狀態 | C0030 agenote-repoinit | C0026／C0029 |
