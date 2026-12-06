# Peer-Team Windows

**PeerTeamCCA** 是 **Peer-Team Windows** 的 GitHub 發布專案，提供 Windows 安裝包與版本紀錄。名稱中的 **CCA** 代表三位一起開發與驗收這套工具的 AI 協作者。

- 第一個 **C** 代表 **Codex**，負責設計、實作與整合。
- 第二個 **C** 代表 **Claude**，負責邏輯與程式碼審查。
- **A** 代表 **Antigravity**，負責 Windows 實測與驗收。

軟體沿用 **Peer-Team Windows** 的名稱，協作用的命令為 `peer-team`。

## 下載與驗證

到 [GitHub Releases](https://github.com/mathersky/PeerTeamCCA/releases) 選擇所需版本。安裝方式與第三方元件授權以該版本 ZIP 隨附的文件為準。

下載後可在 PowerShell 執行下列指令，將結果與發行頁列出的 SHA-256 比對。請將範例檔名換成實際下載的 ZIP。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\下載的安裝包.zip'
```

2.3.0 是協作後端的基準版。
