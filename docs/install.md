# 安裝

首版走 Windows 路徑。安裝 [Git](https://git-scm.com/downloads/win)、[Obsidian](https://obsidian.md/download)、[Node.js](https://nodejs.org/en/download) 22 或以上，以及 [Codex CLI](https://developers.openai.com/codex/cli)。開啟 PowerShell，確認 `git --version`、`node --version` 和 `codex --version` 有輸出。

在準備放兩個 repo 的資料夾執行：

```powershell
git clone https://github.com/TaylorShiehUSI/llm-wiki-starter.git
git clone https://github.com/TaylorShiehUSI/llm-wiki-local-web.git
Copy-Item -Recurse .\llm-wiki-starter\example-vault .\llm-wiki-demo
Set-Location .\llm-wiki-local-web
git switch --detach f29b76c905b36d68a5f0588f1dcdfbb01188ccbc
npm.cmd ci
npm.cmd run build
```

請在尚無 `llm-wiki-demo` 的位置建立副本。接著在 Obsidian 選擇「開啟資料夾作為 Vault」，選 `llm-wiki-demo`，開啟 `wiki/index.md`。工作台使用固定 Git 版本，以便依相同介面重跑案例。

[繼續設定](configuration.md)
