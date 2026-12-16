# Brief Contract（概念源自 pstack orchestrate/swarm/arena）

Subagent 不繼承對話。Brief 是派工的全部契約，缺欄＝未想清楚，不派。

## 九欄格式
```
GOAL       一句話成果，陌生人可執行
SCOPE      可寫範圍；不可寫範圍；每 worker 獨立寫入區（消除共享狀態）
CONTEXT    檔案路徑與事實；依賴的上游報告全文貼入（worker 看不到 sibling）
ACCEPTANCE 可檢查判準，逐行
VERIFY     驗證方式（指令/實測路徑）與已知陷阱
TIMEBOX    時間/輪次上限；到期回 partial 並停
FORBIDDEN  禁止事項（不送出、不付款、不擴張範圍等）＋任務專屬禁令
REPORT     狀態 PASS/ISSUES/BLOCKED、證據、偏差、建議後續
STANDING   常設命令逐字貼入（安全紅線、格式、語言），不靠 worker 記憶
```
小任務可縮成一段，但 GOAL、SCOPE、VERIFY、TIMEBOX、REPORT **`MUST NOT`** 省（TIMEBOX 是成本防護，不得因小任務省略）。

## 派工規則
1. **形狀先宣告**：partition（切分）／race（同題競速，宣告 first-pass/rank-all/best-of）／arena（多候選＋rubric 先行＋graft 不平均）。
2. **Pilot 先行**：平行派工前先跑一單位，驗證 brief 與驗收方式，再放大。
3. **Fresh 預設**：新工作開新 subagent 帶 consolidated scope；續用舊的只限狀態搬不走（未提交變更、執行中程序）。
4. **掉隊處理**：worker 失敗以 N-1 繼續並標記；回報缺證據重派一次，再缺記 gap；gap 不算 pass，不靜默重做掩蓋缺口。
5. **彙整責任**：父 agent 驗收產出、寫自己的結論，不轉貼子報告了事；子報告與證據不符時以證據為準。
6. **成本宣告**：派工前 **`MUST`** 寫明 worker 總數、輪次上限與 token 預算量級；達預算 80% 先回報，超限回 partial 並停，未經 owner 同意 **`MUST NOT`** 續跑。
7. **深度上限**：subagent 不得再派工超過系統深度；需要巢狀時回報父 agent 重新切分。
