# Handbook Overview

> **Purpose** — 提供整本手冊的閱讀地圖，說明每個資料夾的角色與彼此關係，並定位 LEH 於 AIOS 之中。
> **Version** — V0.2
> **Owner** — Louis Lin (林祿偉)
> **Status** — Active
> **Last Updated** — 2026-06-25

## 1. 為什麼需要這本手冊

過去每個專案（CivilGo、LFEC、Factory Dashboard、品評系統、小福系統）都各自重新發明慣例：相同的部署陷阱踩第二次、相同的版本失控（context drift）再發生一次。LEH 的目的是把這些慣例「一次寫對、之後引用」。

## 2. 資料夾角色

| 資料夾 | 角色 | 何時使用 |
|--------|------|----------|
| `constitution/` | **最高法**（系統憲法，統御一切） | 任何設計 / 決策的最終依據 |
| `docs/` | 工程標準 + 治理 + 階層 + 生命週期（怎麼做） | 建立或修改任何系統前先查 |
| `prompts/` | AI 協作的指令庫（四方 AI） | 要請 AI 做事時複製對應 prompt |
| `templates/` | 可重用樣板 | 新增文件 / 規格 / 發布時 |
| `specs/` | 規格書（要做什麼） | 定義一個系統的需求與邊界 |
| `releases/` | 發布紀錄（做了什麼） | 每次釋出版本 |
| `research/` | 技術決策筆記（為什麼） | 評估技術方案時 |
| `assets/` | 二進位資源 | 圖片、icon、PWA 資源 |

## 3. 文件四問

每份文件都應回答其中一問：
- `constitution/` → **LAW**（堅持什麼，最高層級）
- `docs/` → **HOW**（怎麼做）
- `specs/` → **WHAT**（做什麼）
- `research/` → **WHY**（為什麼這樣選）

## 4. docs/ 內容地圖

| 文件 | 主題 |
|------|------|
| `01-architecture-standards.md` | single-file PWA 架構標準 |
| `02-version-discipline.md` | 版本紀律 |
| `03-deployment-guide.md` | GitHub Pages 部署 |
| `04-naming-conventions.md` | 命名慣例 |
| `05-knowledge-hierarchy.md` | 知識階層（Constitution → PRD → ADR → Spec → Implementation） |
| `06-work-order-lifecycle.md` | AI 工單生命週期 |
| `07-repository-governance.md` | 治理：審查為合併強制前置 |

## Revision History
| Version | Date | Author | Notes |
|---------|------|--------|-------|
| V0.1 | 2026-06-25 | Louis Lin | 初版總覽 |
| V0.2 | 2026-06-25 | Louis Lin | 新增 constitution 最高層級；資料夾角色表與文件四問更新；新增 docs 內容地圖（05/06/07） |
