# AI Work Order Lifecycle

> **Purpose** — 定義 AI Work Order 從草擬到釋出的標準狀態流程，使每張工單可被追蹤與審查。
> **Version** — V0.1
> **Owner** — Louis Lin (林祿偉)
> **Status** — Active
> **Last Updated** — 2026-06-25

## 1. 狀態流程

```text
Draft → Assigned → Running → Submitted → Architecture Review → Revision → Accepted → Released
                                              │                    ▲
                                              └──── 未通過 ─────────┘
```

## 2. 各狀態定義

| 狀態 | 意義 | 主責 | 進入條件 |
|------|------|------|----------|
| **Draft** | 工單草擬中 | ChatGPT (PMO) | 需求被提出 |
| **Assigned** | 已指派負責 AI | ChatGPT (PMO) | 角色、目標、驗收明確 |
| **Running** | 執行中 | 被指派之 AI | 工單已指派 |
| **Submitted** | 交付待審 | 被指派之 AI | 產出完成並自驗 |
| **Architecture Review** | 架構審查中 | ChatGPT (Architecture/Review) | 已提交 |
| **Revision** | 退回修訂 | 原負責 AI | 審查未通過 |
| **Accepted** | 審查通過 | ChatGPT (Review) | 符合 Constitution 與驗收標準 |
| **Released** | 正式釋出 | Claude (Repository) | 已合併、CHANGELOG 與版本已更新 |

## 3. 規則

- **無審查不得 Accepted**：任何工單未通過 Architecture Review，不得進入 Accepted（見 `docs/07-repository-governance.md`）。
- **Revision 可循環**：Revision → Architecture Review 可重複，直到 Accepted。
- **Released 必附痕跡**：釋出時必更新 `CHANGELOG.md`、遞增受影響文件版本、補 Revision History。
- **可追溯**：每張工單以 `LEH-NNN[R]` 編號；修訂版加 `R` 後綴（如本次 `LEH-001R`）。

## 4. 工單樣板
使用 `templates/work-order-template.md`。

## Revision History
| Version | Date | Author | Notes |
|---------|------|--------|-------|
| V0.1 | 2026-06-25 | Louis Lin | 初版工單生命週期 |
