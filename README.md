# Louis Engineering Handbook (LEH)

> **Purpose** — 作為 **AI Operating System (AIOS)** 內的「工程知識層 (Engineering Knowledge Layer)」，統一所有自建系統的工程慣例、知識階層與 AI 協作流程；由 Design Constitution 統御。
> **Version** — V0.2
> **Owner** — Louis Lin (林祿偉)
> **Status** — Active (Draft)
> **Last Updated** — 2026-06-25

---

## 1. Project Vision

Louis Engineering Handbook（以下簡稱 **LEH**）**不只是工程手冊**；它是 **AI Operating System (AIOS)** 之中的**工程知識層 (Engineering Knowledge Layer)**。

LEH 把過去散落在各專案中的工程慣例——single-file vanilla JS PWA 架構、Firebase Realtime Database 模式、GitHub Pages flat 部署、嚴格版本紀律（version discipline）、AI 分工流程——收斂為可引用、可審查、可演進的知識層，並接受最高層級的 **Design Constitution** 統御（見 `constitution/`）。

### 系統階層 (System Hierarchy)

```text
AI Operating System (AIOS)        ← 統御一切的作業系統層
        ▼
Louis Engineering Handbook (LEH)  ← 工程知識層（本 repo）
        ▼
Factory Dashboard                 ← 營運 / 執行層
        ▼
Projects                          ← 各專案實作（CivilGo、LFEC、品評系統…）
```

> LEH 向上承接 AIOS 與 Design Constitution，向下供給 Factory Dashboard 與各 Projects 共用的工程標準與知識。

核心信念（Self-builder ethos）：
- **Own your tools.** 自己建構、自己擁有工具，而非依賴 off-the-shelf 平台。
- **Single file first.** 預設以單檔 HTML + vanilla JS 交付，資料放在可編輯的 JSON / Excel。
- **Traceable change.** 每一次變更都要可追溯、最小範圍、附帶版本號。
- **Documents are versioned artifacts.** 文件與程式碼一樣，要有 Version / Owner / Status / Revision History。

---

## 2. Folder Structure

```text
Louis-Engineering-Handbook/
├── README.md            # 本檔：願景、結構、啟動、AI 流程、貢獻指南
├── LICENSE              # MIT License
├── CHANGELOG.md         # 全 repo 的變更歷史 (Keep a Changelog 格式)
├── .gitignore           # 忽略規則：env / 憑證 / OS / 編輯器 / build
├── constitution/        # 最高層級：Design Constitution（系統憲法，統御全 repo）
├── docs/                # 工程標準與指南 (architecture / version / governance / lifecycle)
├── prompts/             # AI Prompt Library (Claude / ChatGPT / Gemini / Copilot)
├── templates/           # 可重用樣板 (document / spec / release / work order)
├── specs/               # 規格書 (SPEC-XXX-NNN)
├── releases/            # 版本發布紀錄 (vMAJOR.MINOR.PATCH)
├── research/            # 技術研究筆記 (decision records)
└── assets/              # 圖片、icon、PWA 資源 (非 Markdown 二進位檔)
```

---

## 3. How to Start

1. **Clone / 下載 repo**
   ```bash
   git clone https://github.com/LouisLin2026/Louis-Engineering-Handbook.git
   cd Louis-Engineering-Handbook
   ```
2. **先讀核心文件（依序）**
   - `constitution/DESIGN-CONSTITUTION.md` — 系統憲法（最高層級，先讀）
   - `docs/00-overview.md` — 手冊總覽
   - `docs/05-knowledge-hierarchy.md` — 知識階層
   - `docs/01-architecture-standards.md` — single-file PWA 架構標準
   - `docs/02-version-discipline.md` — 版本紀律規則
3. **新增任何文件時，複製樣板**
   - 一般文件 → `templates/document-template.md`
   - 規格 → `templates/spec-template.md`
   - 發布 → `templates/release-note-template.md`
4. **每次提交都更新 `CHANGELOG.md`，並遞增受影響文件的 Version。**

---

## 4. AI Workflow

LEH 採**四方 AI 分工**，沿一條端到端流水線推進。每個角色有明確的 Input / Output / 禁止事項，詳見 `prompts/`。

### 流水線 (Pipeline)

```text
Idea → Architecture → Research → Review → Implementation → Architecture Review → Release
```

### 角色責任 (Responsibilities)

| AI | 主責 (Responsibility) | 對應階段 |
|----|----------------------|----------|
| **ChatGPT** | PMO、Architecture、Review | Idea / Architecture / Review / Architecture Review |
| **Gemini** | Research、Best Practice、Risk Analysis | Research |
| **Claude** | Implementation、Repository | Implementation / Release |
| **Copilot** | Microsoft Platform、Automation | 跨階段（M365 / Power Platform 整合與自動化） |

**流程說明：** ChatGPT 立案與架構 → Gemini 研究與風險分析 → ChatGPT 審查 → Claude 實作與進 repo → ChatGPT 做 Architecture Review → 通過後 Release。每張工單的狀態流轉見 `docs/06-work-order-lifecycle.md`。

詳細 prompt 與禁止事項見 `prompts/README.md`。

---

## 5. Contribution Guide

本 repo 為個人工程手冊，貢獻流程刻意輕量但要求紀律：

- **Branch / 直接編輯皆可**，但每次變更必須：
  1. 更新該文件 metadata 的 **Version** 與 **Revision History**。
  2. 在 `CHANGELOG.md` 新增一條對應紀錄。
  3. **通過 Review 才能 Merge**：任何文件未通過審查不得合併、不得成為正式文件（見 `docs/07-repository-governance.md`）。未審查文件 Status 最高僅能為 `Draft`。
- **Commit message 格式：** `type(scope): summary`
  - `type` ∈ `docs | spec | prompt | template | research | chore`
  - 例：`docs(architecture): add Firebase RTDB section`
- **版本號規則（文件層級）：** `V<major>.<minor>`，重大重寫進 major，內容增補進 minor。
- **禁止事項：**
  - 不得提交任何憑證、密碼、API key、`.env`（見 `.gitignore`）。
  - 不得留下 placeholder 或 TODO 佔位內容於 `main`。
  - 不得破壞既有文件的 metadata 區塊。

---

## Revision History
| Version | Date | Author | Notes |
|---------|------|--------|-------|
| V0.1 | 2026-06-25 | Louis Lin | 初版 README |
| V0.2 | 2026-06-25 | Louis Lin | 重新定位為 AIOS 工程知識層；新增系統階層；AI Workflow 改為四方 7 階段流水線；How to Start 與 Contribution Guide 納入 Constitution 與強制審查 |

---

## License

本專案採 [MIT License](./LICENSE)。
