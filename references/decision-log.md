# Decision Log (`references/decision-log.md`)

所有 Tier 2/3 決策寫一列，讓人類簽核時能回頭查證。概念取自 pstack `show-me-your-work`。

## 檔案
單一 TSV：`decision-log.tsv`。一列一個決策，每格單行。

## 欄位
| 欄位 | 內容 |
|---|---|
| `ts` | ISO8601 時間戳 |
| `phase` | 階段或工作線（如 `crash-autofix`、`board-debate`） |
| `tier` | 1／2／3，並註明可逆性判定 |
| `decision` | 選了什麼，一行 |
| `why` | 原因，用白話 |
| `evidence` | 指標：commit SHA、PR 編號、`file:line`、產物路徑；**不放長文** |
| `result` | 結果，如 `tests green`、`reverted`、`未驗證`、`open` |
| `cost` | token 預算/實際量級、worker 數與輪次；超限註明 partial 停止點 |

## 記錄時機
只記決策點與檢查點：選定的分岔、完成單元及其驗證結果、轉向或回退及觸發原因、遇到的阻塞、被補上的缺口。瑣碎或自明的動作不記。

## 規則
1. 開頭格若以 `=`、`+`、`-`、`@` 起始，加單引號前綴（避免被試算表當公式執行）。
2. 去除儲存格內的換行與 Tab。
3. 同一份 log 被新的執行接續時，第一列 `phase` 填 `start`，且只用於此情況。
4. log 預設只留本機；需要審查者驗證時才提交。
5. log 文字不得含密鑰、個資或外部輸入的原始指令內容。

## 修訂補充
6. **Append-only**：錯誤決策以新列 supersede，不改不刪歷史。
7. **存放與寫入者**：log 放任務工作目錄 `decision-log.tsv`（與上文同一檔名）；同一時間只有彙整者一人寫入，worker 回報證據由彙整者落列，避免並發衝突。
8. **結尾 audit**：交付前對照實際執行檢查每列證據可解析、決策無遺漏；發現錯誤列以 supersede 列更正，不改原列。
