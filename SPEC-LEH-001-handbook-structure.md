# SPEC-LEH-001: Handbook 結構

> **Purpose** — 定義 Louis Engineering Handbook 的資料夾結構與文件規範，並定位其為 AIOS 工程知識層。
> **Version** — V0.2
> **Owner** — Louis Lin (林祿偉)
> **Status** — Active
> **Last Updated** — 2026-06-25

## 1. 背景
過去工程慣例散落各專案，需一個獨立、可版本控管的中央手冊。

## 2. 目標
- 每個資料夾角色單一且明確。
- 每份文件具備 Purpose / Version / Owner / Status / Revision History。
- 任何人（或 AI）可依樣板新增文件而不破壞一致性。

## 3. 非目標
- 不包含任何專案的實際程式碼。
- 不取代各系統自身的 repo。

## 4. 功能需求
| ID | 需求 | 優先 |
|----|------|------|
| FR-1 | 提供 docs/prompts/templates/specs/releases/research/assets 七大目錄 | Must |
| FR-2 | 提供四套樣板 | Must |
| FR-3 | 全文件具標準 metadata 區塊 | Must |
| FR-4 | 根目錄含 README / LICENSE / CHANGELOG / .gitignore | Must |
| FR-5 | 新增 `constitution/` 為最高層級目錄，含 Design Constitution（五大原則） | Must |
| FR-6 | 提供知識階層文件（Constitution → PRD → ADR → Spec → Implementation） | Must |
| FR-7 | 提供 AI Work Order 生命週期文件（Draft…→…Released） | Must |
| FR-8 | 提供 Repository Governance：審查為合併（Merge）強制前置 | Must |
| FR-9 | 將 LEH 定位為 AIOS 之工程知識層（AIOS → LEH → Factory Dashboard → Projects） | Must |

## 5. 技術約束
- 純 Markdown，GitHub-friendly，可直接上傳。
- 不得含憑證或佔位文字。

## 6. 驗收標準
- [x] 七大目錄齊備（+ `constitution/` 共八）
- [x] 全檔含 metadata
- [x] README 含 Vision / Structure / How to Start / AI Workflow / Contribution Guide
- [x] `constitution/DESIGN-CONSTITUTION.md` 含五大原則
- [x] 知識階層、工單生命週期、治理三份文件齊備
- [x] 維持向後相容：既有 V0.1 文件與目錄皆保留，僅新增與修訂

## Revision History
| Version | Date | Author | Notes |
|---------|------|--------|-------|
| V0.1 | 2026-06-25 | Louis Lin | 初版手冊結構規格 |
| V0.2 | 2026-06-25 | Louis Lin | 新增 FR-5~FR-9（constitution / 知識階層 / 工單生命週期 / 治理 / AIOS 定位）；更新驗收標準 |
