# 從查詢到寫回

```mermaid
flowchart TD
    Q["查詢與涵蓋狀態"] --> E["開啟原始證據"]
    E --> I["Inbox 逐檔審核"]
    I --> W["核准寫回"]
    W --> C["修訂 Concept"]
    C --> Q
```

依序讀 [涵蓋狀態](../concepts/query-coverage.md)、[探索 Trail](../trails/coverage-question.md)及[補錄指南](../outputs/query-and-ingest-guide.md)。[工作台 Project](../outputs/workbench-project.md)列出驗收範圍。
