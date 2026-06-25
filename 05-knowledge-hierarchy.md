# Knowledge Hierarchy

> **Purpose** — 定義知識文件的層級與每一層的責任，確保「為什麼 / 要什麼 / 怎麼做 / 做出來」彼此分工不重疊。
> **Version** — V0.1
> **Owner** — Louis Lin (林祿偉)
> **Status** — Active
> **Last Updated** — 2026-06-25

## 1. 層級總覽

```text
Design Constitution   （最高法：價值與不可妥協原則）
        ▼
PRD                   （產品需求：要解決什麼問題、為誰）
        ▼
ADR                   （架構決策：為什麼這樣選、有何取捨）
        ▼
Specification         （規格：要怎麼做、驗收標準）
        ▼
Implementation        （實作：實際程式碼與檔案）
```

## 2. 各層責任

| 層級 | 回答 | 責任 | 變更頻率 | 存放位置 |
|------|------|------|----------|----------|
| **Design Constitution** | 我們堅持什麼 | 定義最高原則，統御一切 | 極低 | `constitution/` |
| **PRD** | 要解決什麼、為誰 | 描述問題、使用者、目標、成功定義 | 低 | `specs/`（PRD-XXX） |
| **ADR** | 為什麼這樣決定 | 記錄單一架構決策、替代方案、取捨 | 中 | `research/` 或 `specs/`（ADR-NNN） |
| **Specification** | 要怎麼做 | 功能需求、約束、驗收標準 | 中 | `specs/`（SPEC-XXX-NNN） |
| **Implementation** | 做出了什麼 | 可運行的程式碼 / 檔案 | 高 | 各專案 repo |

## 3. 規則

- **由上而下繼承**：下層不得違反上層；衝突時以上層為準。
- **單一職責**：PRD 不談技術細節；ADR 不重述需求；Spec 不解釋商業理由。
- **可追溯**：每份 Spec 應指出其所依據的 PRD / ADR；每個 ADR 應指出其所服從的 Constitution 原則。

## 4. 與既有文件對應

- 最高法 → `constitution/DESIGN-CONSTITUTION.md`
- 規格範例 → `specs/SPEC-LEH-001-handbook-structure.md`
- 決策筆記（ADR 雛形）→ `research/single-file-pwa-vs-framework.md`

## Revision History
| Version | Date | Author | Notes |
|---------|------|--------|-------|
| V0.1 | 2026-06-25 | Louis Lin | 初版知識階層（Constitution → PRD → ADR → Spec → Implementation） |
