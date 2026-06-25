# Changelog

本檔記錄整個 Louis Engineering Handbook 的變更，格式遵循 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/)，版本遵循 [Semantic Versioning](https://semver.org/lang/zh-TW/)。

> **Purpose** — 提供全 repo 的單一變更時間軸。
> **Version** — V0.2
> **Owner** — Louis Lin (林祿偉)
> **Status** — Active
> **Last Updated** — 2026-06-25

---

## [Unreleased]
### Planned
- 補充 `docs/08-testing-strategy.md`
- 新增 `prompts/refactor-prompt.md`
- 將 `assets/` PWA icon 實際補齊（192 / 512）

## [0.2.0] - 2026-06-25
> Work Order: **LEH-001R**（修訂任務）。Basis: Architecture Review。Accepted references: Gemini Engineering Research Round 1、Round 2、Microsoft Copilot Microsoft 365 Strategy。
### Added
- `constitution/`（**最高層級**新目錄）：`DESIGN-CONSTITUTION.md`（Second Brain / Prime Directive / 5-Minute Rule / Subtraction / System Promise 五大原則）與 `README.md`。
- `docs/05-knowledge-hierarchy.md`：知識階層 Constitution → PRD → ADR → Spec → Implementation 及各層責任。
- `docs/06-work-order-lifecycle.md`：AI 工單生命週期 Draft → Assigned → Running → Submitted → Architecture Review → Revision → Accepted → Released。
- `docs/07-repository-governance.md`：治理規則——Review 為 Merge 之強制前置；未審查文件不得成為正式文件。
- `prompts/copilot-platform-prompt.md`：新增第四方 AI（Microsoft Copilot）之平台與自動化 prompt。
### Changed
- `README.md` (V0.1 → V0.2)：重新定位 LEH 為 **AIOS 工程知識層**；新增系統階層（AIOS → LEH → Factory Dashboard → Projects）；AI Workflow 改為四方 AI（ChatGPT/Gemini/Claude/Copilot）之 7 階段流水線；How to Start 與 Contribution Guide 納入 Constitution 與強制審查；補 Revision History。
- `prompts/README.md` (V0.1 → V0.2)：分工總覽擴為四方 AI 並加入流水線與責任對應。
- `docs/00-overview.md` (V0.1 → V0.2)：新增 constitution 最高層級；資料夾角色表更新；文件三問→四問；新增 docs 內容地圖。
- `specs/SPEC-LEH-001-handbook-structure.md` (V0.1 → V0.2)：新增 FR-5~FR-9 與更新驗收標準。
### Compatibility
- **向後相容**：所有 V0.1 文件與目錄皆保留，無刪除、無重新命名；本版僅新增目錄/文件並修訂受影響文件。

## [0.1.0] - 2026-06-25
### Added
- 初版 repository 骨架與完整資料夾結構。
- `README.md`：Project Vision / Folder Structure / How to Start / AI Workflow / Contribution Guide。
- `docs/`：總覽、架構標準、版本紀律、部署指南、命名慣例（共 5 份）。
- `prompts/`：Claude / ChatGPT / Gemini 三方 prompt 與分工說明。
- `templates/`：document / spec / release note / work order 四套樣板。
- `specs/`：SPEC-LEH-001（手冊結構）、SPEC-AIOS-001（AI Operating System 紀錄）。
- `releases/`：v0.1.0 發布紀錄。
- `research/`：single-file PWA vs framework、Firebase RTDB patterns 兩篇研究筆記。
- `assets/`：資源命名與 PWA icon 規範。
- `LICENSE`（MIT）、`.gitignore`。

### Notes
- 本版本為 **V0.1 Draft**，所有文件 metadata 已建立 Revision History。
