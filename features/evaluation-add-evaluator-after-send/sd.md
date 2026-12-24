# SD: 考核發送後補加評核者

| 項目 | 內容 |
|---|---|
| 對應 SA | [./sa.md](./sa.md) |
| 狀態 | 已確認、已實作（2026-12-04）；待 Steven 在畫面上驗收 |
| 建立日期 | 2026-12-04 |

## 0. 白話摘要

後端新增兩支 API：一支「補加評核者」、一支「通知新評核者」；前端在批次明細頁加一顆按鈕與一個對話框。
不改資料表結構、不新增權限、不新增套件。
關鍵技術選擇是補加用資料庫的「只追加」動作，而不是沿用既有「整份名單重寫」的修改 API，
這樣既有評分絕對不會被動到。
最大的取捨是測試：後端目前完全沒有測試工具，建議把人選檢查抽成獨立函式，用 Node 內建的測試指令驗證，
其餘情境照 `.feature` 手動驗收（見 §10）。

## 1. 系統架構

| Repo | 檔案 | 異動 |
|---|---|---|
| Backend | `controllers/evaluation.js` | 新增 `addEvaluators`、`notifyAddedEvaluators` 兩個 handler |
| Backend | `routes/evaluation.js` | 新增兩條路由 |
| Backend | `utils/evaluatorAdditions.js`（新） | 純函式：檢查補加請求、整理成要寫入的評核者資料 |
| Backend | `utils/evaluatorAdditions.test.js`（新） | 上述純函式的單元測試（Node 內建 test runner） |
| Backend | `controllers/notificationEmail.js` | `sendEvaluationBatchNotification` 增加 `onlyUserIds` 選項 |
| Backend | `package.json` | 新增 `"test": "node --test"` script（不新增套件） |
| Frontend | `src/components/EvaluationAddEvaluatorDialog.vue`（新） | 補加評核者對話框 |
| Frontend | `src/pages/evaluation-management/[batchId].vue` | 已發送狀態的操作欄加按鈕、掛上對話框、通知確認 |

明確不動：考核表單模板、自評、出勤、評分提交（`submitScores`）、既有 `update`／`create`／`copy`／`recallBatch`。

## 2. API 設計

| Method | Path | 說明 | 權限 |
|---|---|---|---|
| POST | `/evaluations/:id/evaluators` | 替已發送批次中的單筆考核補加評核者 | `EVALUATION_MANAGEMENT_MANAGE` |
| POST | `/evaluations/:id/evaluators/notify` | 對這筆考核中指定的待填評核者發送考核填寫通知 | `EVALUATION_MANAGEMENT_MANAGE` |

### POST `/evaluations/:id/evaluators`

Request：

```json
{
  "evaluators": [
    { "user": "<userId>", "visibleParts": [0, 1], "partSegmentIndex": { "0": 1 }, "fillsSpecialAchievement": false }
  ]
}
```

Response 200：

```json
{
  "success": true,
  "message": "已補加 1 位評核者",
  "result": {
    "evaluation": { "...": "更新後的考核" },
    "addedUserIds": ["<userId>"],
    "pastDue": false
  }
}
```

處理順序（任何一步失敗就整批拒絕、不寫入）：

1. 找考核 → 不存在回 404。
2. 考核必須屬於批次，且批次 `status === 'sent'`、考核 `status === 'in_progress'`。
   批次為籌備中時，以 `lastSentAt` 是否有值區分「被收回」（409）與「從未發送」（400）。
3. 用純函式檢查請求：至少一位、同批不重複、不在既有名單內、每位至少一個落在表單範圍內的可見部分。
4. 查使用者：全部存在且 `isActive === true`；不可有 `employeeLink` 等於被考核者的帳號。
5. 表單未開啟特殊事蹟時，`fillsSpecialAchievement` 強制為 `false`。
6. 寫入：`Evaluation.findOneAndUpdate({ _id, status: 'in_progress', 'evaluators.user': { $nin: 新名單 } }, { $push: { evaluators: { $each: [...] } } }, { new: true })`。
   回傳 `null` 代表條件在檢查後被改變（被收回，或別人剛加了同一位）→ 回 409，請使用者重新整理。
7. 寫稽核紀錄（`logUpdate`，前後差異為評核者名單）。
8. 回傳 `pastDue`（批次截止日是否已過），前端據此顯示提醒。

### POST `/evaluations/:id/evaluators/notify`

Request：`{ "userIds": ["<userId>"] }`

- 驗證每個 `userId` 都是這筆考核中 `status === 'pending'` 的評核者，否則 400。
- 呼叫 `sendEvaluationBatchNotification(batch, req.user, { onlyUserIds })`：只對這些人依各自通知偏好寄送，
  **不更新** 批次的 `lastManualBatchNotifyAt`（那個欄位代表「全批次重發」的時間）。
- Response 200：`{ success: true, message: "已通知 1 位評核者" }`。

本功能 API 少且單純，request／response 已寫在本節，不另開 `api-spec.md`。

## 3. DB Schema 異動

無。沿用 `evaluations.evaluators[]` 既有欄位（`user`、`status`、`visibleParts`、`partSegmentIndex`、`fillsSpecialAchievement`）。

## 4. Service / Module 分層

沿用本專案既有風格：`routes/` 掛權限 middleware → `controllers/` 放 handler → 可獨立測試的純邏輯放 `utils/`
（比照同模組的 `utils/evaluatorVisibleParts.js`）。不引入新的分層。

## 4.5 前端分層

本專案是 Vuetify 舊架構，沒有 `shared/ui` 與 `modules/` 分層，沿用既有慣例。

### 4.5.1 新元件歸屬

| 元件 | 歸屬 | 理由 |
|---|---|---|
| `EvaluationAddEvaluatorDialog.vue` | `src/components/` | 比照既有 `EvaluationBatchDetailBar.vue`；`[batchId].vue` 已超過 3000 行，不再往裡面塞 |

### 4.5.2 三個必答問題

- 需要新增 `App*` 包裝嗎？→ 不需要（本專案無此機制）。
- 需要動全域 component theme 嗎？→ 不需要。
- 有沒有跟既有共用元件重複的樣式？→ 評核者列（選人、可見部分、分段、特殊事蹟）與 `[batchId].vue` 內既有編輯對話框相似。
  本次**不重構**既有對話框（避免動到籌備中的編輯流程），新元件比照其樣式；之後若要整併另案處理。

### 4.5.3 畫面與狀態

| 畫面 | loading | 空 | 錯誤 | 正常 |
|---|---|---|---|---|
| 補加評核者對話框 | 送出時按鈕 loading、欄位停用 | 尚未新增任何列時顯示一列空白列 | 後端訊息以 snackbar 顯示；409 時關閉對話框並重新整理列表 | 目前評核者唯讀清單＋新增列 |
| 通知確認 | 送出時按鈕 loading | 不適用 | 失敗時 snackbar 提示「補加已完成，但通知未送出」 | 成功 snackbar |

## 5. 認證與授權方式

- 沿用 `auth.jwt` + `checkPermission('EVALUATION_MANAGEMENT_MANAGE')`。
- 不新增 permission code。

## 6. 安全與稽核（必填）

| 欄位 | 內容 |
|---|---|
| 敏感欄位保護 | 不新增敏感欄位。補加 API 回傳的考核資料與既有 `update` 相同範圍，只給具管理權限者 |
| Audit log | 補加：`logUpdate(req.user, evaluation, 'evaluations', 補加前, 補加後)`，差異為評核者名單。通知：沿用既有通知流程，不另寫稽核 |
| 備份 / 還原 | 不影響 |
| 錯誤處理與告警 | 沿用既有：驗證失敗回 400／403／404／409 與中文訊息；未預期錯誤 `console.error` 後回 500「未知錯誤」 |
| 測試資料策略 | 單元測試只用假 ID 與假資料，不連資料庫、不含任何真實員工資料。手動驗收使用開發環境既有測試帳號 |

額外防護：通知 API 的收件人限定為該筆考核的待填評核者，不能拿來對任意使用者發信。

## 7. 效能與非功能需求

- 單筆考核、一次最多補加數位評核者，資料量極小，沿用既有標準。
- 併發：寫入採單一原子 `$push` 並帶條件（見 §2 步驟 6），避免重複加入，也不與 `submitScores` 的整筆儲存互相覆蓋
  （`findOneAndUpdate` 不遞增 `__v`，不會讓進行中的 `save()` 出現版本衝突）。

## 8. 錯誤碼

| 情境 | HTTP Status | 訊息 |
|---|---|---|
| 未登入 | 401 | 既有 |
| 無管理權限 | 403 | 既有 |
| 考核不存在／ID 無效 | 404／400 | 找不到此考核／無效的考核 ID |
| 非批次考核 | 400 | 非批次考核無法補加評核者 |
| 批次籌備中 | 400 | 籌備中的考核請使用編輯調整評核者 |
| 批次或考核狀態不符（已收回） | 409 | 批次已收回，請重新整理後再試 |
| 未提供任何評核者 | 400 | 請至少新增一位評核者 |
| 同批重複 | 400 | 評核者重複：<姓名> |
| 已在名單內 | 400 | <姓名> 已在評核者名單內 |
| 被考核者本人 | 400 | 不可將考核對象本人加為評核者 |
| 帳號停用或不存在 | 400 | <姓名或「部分人選」> 帳號已停用或不存在 |
| 可見部分無效 | 400 | 請為每位評核者選擇至少一個可見部分 |
| 寫入時條件已變 | 409 | 評核者名單已變動，請重新整理後再試 |
| 通知對象不是待填評核者 | 400 | 通知對象必須是此考核的待填評核者 |

## 9. 測試策略

後端目前沒有任何測試工具（`package.json` 只有 `dev`、`start`），所以流程文件預設的 `jest-cucumber` 無法直接使用。

| 層級 | 做法 | 涵蓋情境 |
|---|---|---|
| 單元測試（自動） | `utils/evaluatorAdditions.test.js`，Node 內建 `node --test`，不新增套件 | Rule 4（已在名單、重複、空名單）、Rule 5（可見部分、特殊事蹟強制關閉）、Rule 6（一位不合格就整批不合格） |
| API 手動驗證 | 對本機後端實際呼叫兩支 API | Rule 1（權限）、Rule 2（批次狀態）、Rule 3（既有評分不變）、Rule 8（通知收件人） |
| 畫面手動驗收 | 依 `.feature` 逐條在瀏覽器操作 | 全部 15 個情境，含 Rule 7（新評核者填寫）與 Rule 9（稽核紀錄） |

`.feature` 檔本次作為規格與驗收清單，不接自動化（理由與選項見 §10）。

## 10. 待決策事項

### D1. 後端要不要為這個功能加測試工具？

| 選項 | 說明 | 取捨 |
|---|---|---|
| **A. 純函式＋Node 內建測試（建議）** | 把人選檢查抽成獨立函式，用 Node 自帶的測試指令驗證；其餘手動驗收 | 不裝任何新套件，最容易出錯的檢查邏輯有自動測試；但權限、資料庫寫入仍靠手動 |
| B. 裝 Jest + jest-cucumber + 記憶體資料庫 | 讓 `.feature` 的情境可以自動跑 | 涵蓋最完整，但要新增 3 個以上套件，還要替這個沒有測試基礎的舊專案搭一套環境，工作量可能比功能本身大 |
| C. 完全不寫自動測試 | 全部手動驗收 | 最快，但檢查邏輯日後被改壞不會有人發現 |

建議 A：這是舊專案上的補救性小功能，B 的成本不成比例；A 至少把最容易錯的地方守住。

### D2. 分支從哪裡開？

本專案的 `GIT_FLOW.md` 規定 `feature/xxx` 從 `develop` 開、PR 回 `develop`；流程文件 06 寫的是從 `main` 開。
建議**照專案自己的規定從 `develop` 開**，前後端各一支 `feature/evaluation-add-evaluator-after-send`。

### D3. 兩個 repo 目前未提交的修改

- Backend：`controllers/evaluation.js`（已修改）、`utils/evaluatorVisibleParts.js`（新檔）——「評核者至少一個可見部分」檢查，本功能會直接用到。
- Frontend：`src/pages/evaluation-management/[batchId].vue`（已修改）。

建議 Steven 先把這些在 `develop` 上各自 commit，我再從那之後開功能分支，兩件事的紀錄才不會混在一起。
替代做法：直接帶著這些修改開分支，一起進同一支 PR。

### 決策結果（2026-12-04，Steven）

| 項目 | 決定 |
|---|---|
| D1 測試工具 | A：純函式＋Node 內建測試，不新增套件 |
| D2 分支 | **不開功能分支，直接在 `develop` 上實作**（偏離 `GIT_FLOW.md` 與流程文件 06，Steven 指定） |
| D3 未提交的修改 | 帶著一起做，不另外先 commit |

## 11. 實作紀錄與驗證狀態（2026-12-04）

- 自動測試：`npm test`（`utils/evaluatorAdditions.test.js`）20 項通過。
- 流程驗證：以記憶體替身（不連資料庫）執行兩支 handler 的 18 個分支，全部通過；該腳本為一次性驗證，未放入 repo。
- 路由：本機後端對新路由未帶 token 回 401，確認已掛載且受登入保護。
- 前端：ESLint 通過；開發伺服器可正常編譯新元件與頁面。
- **尚未驗證**：實際登入後的畫面操作、真實資料庫寫入、通知實際寄送、稽核紀錄畫面、375px 手機寬度。
  原因：本機後端連的是遠端資料庫，且需要真實帳號登入，AI 不應代為操作。需 Steven 依 `.feature` 手動驗收。
- 與設計的差異：無功能性差異。另外替既有「查看評分」圖示鈕補了滑鼠提示文字，與新按鈕一致。

### 2026-12-04 驗收回饋後的調整（Steven 看過畫面後提出）

| 問題 | 調整 |
|---|---|
| 目前評核者有幾十位時，要捲過整份名單才能新增 | 「新增評核者」移到上方；「目前評核者」移到下方並可收合，收合時顯示總人數與各狀態人數。5 位以下預設展開，超過則預設收合；展開後高度上限約 6 列，區塊內捲動 |
| 既有評核者姓名顯示「（帳號已停用）」不一定正確 | 原本用前端的啟用帳號清單對姓名，但該清單也排除系統帳號，對不到不代表停用。改由 `GET /evaluations/by-batch/:batchId` 額外回傳 `evaluatorUsers`（每位評核者的 `_id`、`name`、`isActive`，只取這三欄），真的停用才標示；完全查不到時顯示「（無法取得姓名）」 |
| 可見部分標籤過長時擠成一列、要按箭頭才看得到 | 新對話框的標籤改為自動換行。既有編輯對話框未動 |

`evaluatorUsers` 為既有列表 API 的**新增欄位**（原有欄位不變），權限沿用該 API 的檢視／管理權限。
驗證：以記憶體替身確認只選取 `name isActive`、不帶出其他帳號欄位、無評核者時不查詢；畫面仍待 Steven 驗收。
