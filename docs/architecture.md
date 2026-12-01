# 軟體元件架構

| 元件 | 職責 |
| --- | --- |
| Obsidian Vault | 保存原始證據、Markdown Wiki 與治理規則。Obsidian 負責閱讀與導航。 |
| AGENTS.md | 說明 Agent 如何讀取、引用、連結和維護筆記。 |
| Codex CLI | 依現有資料做唯讀問答或草擬更新，使用登入帳號提供的雲端推理。 |
| 本機工作台 | 關鍵字查找、原文預覽、問答與 Inbox 審核。使用者核准後，由後端備份並寫回。 |

```mermaid
sequenceDiagram
    actor U as 使用者
    participant W as 本機工作台
    participant C as Codex CLI
    participant V as Vault
    U->>W: 發問或分析 Inbox
    W->>C: 啟動唯讀分析
    C->>V: 讀取 Markdown 或唯讀快照
    C-->>W: 回答與來源或更新提案
    W-->>U: 顯示回答或逐檔 Diff
    opt 使用者核准提案
        U->>W: 確認寫回
        W->>V: 核對版本、備份、更新 Wiki
    end
```

工作台預設綁定 `127.0.0.1`。Vault 原檔與執行期資料存本機，用到 AI 問答或提案時，相關文字可能被送往雲端模型。用範例副本可直接操作示範資料。[工作台使用指南](https://github.com/TaylorShiehUSI/llm-wiki-local-web/blob/f29b76c905b36d68a5f0588f1dcdfbb01188ccbc/docs/USER_GUIDE.md)
