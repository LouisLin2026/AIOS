# Design Constitution

> **Purpose** — 定義整個 AI Operating System 與其下所有系統不可妥協的最高原則；為所有設計、架構、實作決策的最終依據。
> **Version** — V0.1
> **Owner** — Louis Lin (林祿偉)
> **Status** — Active
> **Last Updated** — 2026-06-25

> **Authority（效力）** — 本文件為**最高層級文件**。當任何 PRD、ADR、Specification、Implementation 或其他文件與本憲法衝突時，一律以本憲法為準。

---

## 1. Second Brain Principle（第二大腦原則）

整套系統（AIOS → LEH → Factory Dashboard → Projects）是 Louis 的**外部第二大腦**。

- 知識、決策、工具存放在系統裡，而非存放在記憶裡。
- 凡是重要的事，都必須以**可檢索、可版本化**的形式被記錄於系統中。
- 大腦負責思考，系統負責記憶。若一件事只存在於腦中而未進入系統，視同尚未存在。

## 2. Prime Directive（最高指令）

> **每一個系統都必須在「被擁有、簡單、可追溯」的前提下，降低 Louis 的認知負荷。**

- 三者衝突時：**降低認知負荷** 優先——但**絕不**以犧牲「擁有權」或「可追溯性」為代價。
- 任何違反最高指令的設計，無論多吸引人，一律不採用。

## 3. 5-Minute Rule（五分鐘原則）

任何常見任務——找到一份文件、看懂一個工具、上手一個新專案、做一個小修改——都必須能在**五分鐘內**完成。

- 若超過五分鐘，代表**設計失敗**，應簡化設計，而非用更多文件去繞過它。
- 五分鐘是設計品質的量尺，不是建議值。

## 4. Subtraction Principle（減法原則）

> **預設是「移除」，不是「新增」。**

- 每一個新文件、功能、相依套件、資料夾，都必須證明其存在價值；無法證明者一律刪除。
- 簡單來自減法。複雜度是要被主動對抗的，不是被動接受的。

## 5. System Promise（系統承諾）

系統對其擁有者（Louis）的不變承諾：

- **永遠被擁有（Owned）** — 無平台鎖定（no lock-in），可隨時遷移。
- **資料永遠可匯出** — 任何資料都能以開放格式（JSON / Excel / Markdown）取出。
- **Single-file first** — 預設以單檔交付，零建置、打開即用。
- **一切可追溯** — 每次變更皆有版本號與紀錄；沒有隱藏狀態。
- **零憑證外洩** — 任何密碼、PIN、API key 絕不進入 repo。

---

## 6. 與其他文件的關係

```text
Design Constitution   ← 本文件（最高法）
        ▼
PRD（要解決什麼問題）
        ▼
ADR（為什麼這樣決定）
        ▼
Specification（要怎麼做）
        ▼
Implementation（實際程式碼）
```

詳見 `docs/05-knowledge-hierarchy.md`。

## Revision History
| Version | Date | Author | Notes |
|---------|------|--------|-------|
| V0.1 | 2026-06-25 | Louis Lin | 初版系統憲法（採納 Architecture Review 與 Gemini R1/R2、Copilot M365 Strategy 之參考） |
