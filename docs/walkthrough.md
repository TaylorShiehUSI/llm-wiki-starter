# 案例｜把一筆查詢觀察寫回 Wiki

本案例使用自編的工作台測試紀錄。實際執行結果由你在本機核對，範例內容用來練習如何從證據更新筆記。

## 1. 查詢並核對證據

使用乾淨的範例 Vault 副本。在「詢問 Wiki」貼入：

> 請查找編號 KB-DEMO-017 的測試紀錄，這筆紀錄的驗收觀察是什麼？只引用直接記載該編號與觀察的文件，並依本次實際引用的來源類型標示涵蓋狀態。

預期是 `raw_only`，引用 `raw/fixtures/coverage-probe.md`，觀察為原文預覽可顯示標題、測試輸入及結果。打開引文確認。AI 可能引用過廣或漏引，狀態是本次結果。若不同，回到精確關鍵字查詢核對這筆紀錄的位置，保存差異供審核。

## 2. 提交 Inbox 並審核

用「一鍵轉入 Inbox 整理」。若結果沒有提供該按鈕，從 Inbox 新建一筆，附上剛核對的原文路徑和觀察。執行「AI 分析與產生提案」時補充：

> 以 raw/fixtures/coverage-probe.md 為依據，建立 wiki/sources/coverage-probe.md，註明這是自編測試素材。更新 wiki/concepts/query-coverage.md，保留原本四種狀態的定義，補上本次查詢觀察與適用條件，連回新 Source。更新 wiki/index.md 與 wiki/log.md。請保留 Raw、AGENTS.md 及其他筆記。

對照 [預期修訂差異](expected-update.diff)審查證據與連結。差異供人工比較，模型文句可以不同。如果提案缺少必要檔案，補充指示重新分析，或逐檔修正已有草稿。勾選確認過的檔案並按「確認寫回已勾選檔案」。

## 3. 驗收與重跑

- 在 Obsidian 開啟 Concept，確認觀察與適用條件已補入，循 Concept → Source → Raw 回到原始證據。
- 回到 Vault 索引，核對新 Source 入口和 ingest 紀錄。可再查同一題，核對本次實際的引用及狀態。
- 回到原 Inbox 項目點「還原此次寫回」，確認 Concept、索引及紀錄回到寫回前，新 Source 隨該批次移除。重做也可使用新的範例副本。

## 七種角色在哪裡

| 角色 | 範例 |
| --- | --- |
| Raw | [原始測試紀錄](../example-vault/raw/fixtures/coverage-probe.md) |
| Source | [既有工作流摘要](../example-vault/wiki/sources/workbench-guide.md)與實作時新增的測試摘要 |
| Concept | [解讀查詢涵蓋狀態](../example-vault/wiki/concepts/query-coverage.md) |
| Map | [從查詢到寫回](../example-vault/wiki/maps/query-to-writeback.md) |
| Project | [工作台案例實錄](../example-vault/wiki/outputs/workbench-project.md) |
| Trail | [從查無整理到核對原始證據](../example-vault/wiki/trails/coverage-question.md) |
| Output | [查詢與補錄指南](../example-vault/wiki/outputs/query-and-ingest-guide.md) |
