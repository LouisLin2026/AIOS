# Repository Governance

> **Purpose** — 定義文件治理規則：審查（Review）為合併（Merge）的強制前置條件。
> **Version** — V0.1
> **Owner** — Louis Lin (林祿偉)
> **Status** — Active
> **Last Updated** — 2026-06-25

## 1. 核心規則

> **Document Review 是 Merge 的強制前置條件。沒有通過審查的文件，不得成為正式（official）文件。**

- 任何文件在通過 Review 前，Status 最高只能是 `Draft`。
- 通過 Review 後，方可將 Status 升為 `Active` / `Approved` 並合併進 `main`。

## 2. 審查門檻 (Merge Gate)

合併前必須全數通過：

- [ ] 不違反 `constitution/DESIGN-CONSTITUTION.md`。
- [ ] 符合知識階層分工（`docs/05-knowledge-hierarchy.md`）。
- [ ] 已遞增 Version 並更新 Revision History。
- [ ] 已更新 `CHANGELOG.md`。
- [ ] 無 placeholder / TODO 佔位內容。
- [ ] 無憑證、密碼、API key。
- [ ] 維持向後相容（backward compatibility），或已明確標註破壞性變更。

## 3. 角色

| 角色 | 由誰擔任 | 職責 |
|------|----------|------|
| Author | 被指派之 AI（多為 Claude） | 產出 / 修訂文件 |
| Reviewer | ChatGPT (Architecture / Review) | 架構審查、把關 Merge Gate |
| Owner | Louis Lin | 最終裁決、爭議仲裁 |

## 4. 流程連結

文件審查與 AI Work Order 的 `Architecture Review` 狀態對應（見 `docs/06-work-order-lifecycle.md`）。

## Revision History
| Version | Date | Author | Notes |
|---------|------|--------|-------|
| V0.1 | 2026-06-25 | Louis Lin | 初版治理規則：審查為合併強制前置 |
