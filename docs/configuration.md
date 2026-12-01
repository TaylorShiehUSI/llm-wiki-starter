# 設定與初始檢查

1. 在 PowerShell 執行 `codex login`，完成帳號登入。
2. 在工作台 repo 內執行 `.\start-wiki-web.bat`，開啟 [本機工作台](http://127.0.0.1:4310/)。
3. 在「Vault 設定」填入 `llm-wiki-demo` 的完整路徑並儲存。確認 Vault 已連線、找到 AGENTS.md、Codex 已登入。
4. 在「查找」輸入 `KB-DEMO-017`，使用關鍵字搜索並預覽原文。乾淨的範例 Vault 中，精確識別碼只出現在 `raw/fixtures/coverage-probe.md`。

若啟動失敗，在工作台 repo 執行 `.\start-wiki-web.bat --check-only` 檢查。若 4310 已有其他工作台執行個體，請先確認其 Vault 路徑再操作，也可在 PowerShell 設定 `$env:PORT = '4311'` 後重新啟動。

[開始實作案例](walkthrough.md)
