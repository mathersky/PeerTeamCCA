# Peer-Team Windows

**PeerTeamCCA** 是 **Peer-Team Windows** 的 GitHub 發布專案，提供 Windows 安裝包與版本紀錄。名稱中的 **CCA** 代表三位一起開發與驗收這套工具的 AI 協作者。

- 第一個 **C** 代表 **Codex**，負責設計、實作與整合。
- 第二個 **C** 代表 **Claude**，負責邏輯與程式碼審查。
- **A** 代表 **Antigravity**，負責 Windows 實測與驗收。

軟體沿用 **Peer-Team Windows** 的名稱，協作用的命令為 `peer-team`。

## 快速開始

[下載最新正式版](https://github.com/mathersky/PeerTeamCCA/releases/latest) · [逐版變更紀錄](CHANGELOG.md) · [全部版本](https://github.com/mathersky/PeerTeamCCA/releases)

1. 在最新版發行頁下載檔名以 `Windows-x64.zip` 結尾的附件及 SHA-256 清單。GitHub 自動產生的 Source code 壓縮檔只有發行庫文件。
2. 核對下載檔後完整解壓，雙擊「安裝軟體.cmd」。首次使用可在本機檢視並信任四個 Peer-Team Hook。安裝程式會檢查 Git、Codex、Claude 與 Antigravity，依所需模式顯示還缺哪些工具和登入。
3. 初次安裝後開啟 Codex 與「開啟協作終端.cmd」，執行 `peer-team console setup`。新對話保留原生 Codex，明確指定 SOLO、GPTDESIGN、DESIGN、TEAM 或 AUTO 才啟用。
4. 若已有受支援的舊版，先讓派工完成，再使用新版安裝入口。保留備份到驗收完成。要回到前一版本，可用「移除軟體.cmd」。

## 在同一對話切換模式

[2.7.1 下載與驗收](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.7.1)

在訊息開頭輸入下列任一指令即可切換，不用重開 Codex 或重新載入專案。同一對話會沿用原主題、工作進度、模型與推理強度。

| 指令 | 協作方式 |
| --- | --- |
| 回到原生 Codex | 新對話預設狀態。停用協作並撤銷舊權杖，原對話可再次啟用。 |
| SOLO | Codex 獨立執行、驗收與交付。 |
| GPTDESIGN | GPT 席位參與設計，主 Codex 實作與驗收。 |
| DESIGN | 多方設計與審查，Codex 實作與驗收。 |
| TEAM | 共同設計、分工實作、獨立審查與驗收。 |
| AUTO | 依任務選擇策略，明確指定其他模式即可覆蓋。 |

例如先輸入「DESIGN」，接著輸入「切換至 TEAM」，需要獨立收尾時輸入「SOLO」。已在執行的工作會先收束，再於下一個 Hook 或狀態查詢套用最新指令。執行 `peer-team console session status` 查看目前策略與等待原因，請勿分享會話權杖。GPTDESIGN 和外部協作分別保存審查及核准，原有知識紀錄仍按專案授權運作。

### 跨目錄停用

2.7.1 起可在空白資料夾、另一個專案或沒有 Git 的環境直接輸入「停用peerteam」、「回到原生 Codex」或「幫我轉成 Codex 模式」。也可以在該對話的終端執行 `peer-team console session off`。有派工時，等工作安全收束再完成停用。

若要延續原本的設計與審查，回到原工作樹啟用即可。要在其他位置開始不同的工作，停用後請明確輸入「啟用 SOLO，新任務」或「啟用 TEAM，新任務」。新專案不能借用舊專案的核准。

## 2.6.0 起的更新指令

| 在協作終端執行 | 作用 |
| --- | --- |
| `peer-team console update check` | 查詢最新穩定版及目前版本。 |
| `peer-team console update verify` | 下載並核對 GitHub 資產、SHA-256 清單與解壓後的每一個檔案，不變更安裝。 |
| `peer-team console update install` | 有較新正式版時執行相同核對，再備份及更新。 |
| `peer-team console models sync` | 重新讀取模型目錄。手動固定的席位與既有主題保留。 |

主程式和 Codex 外掛分開維護。2.6.0 至 2.7.1 沿用 2.5.1 整合外掛。外掛內容、路徑與信任記錄不變時，更新核心可以沿用原來的 Hook。換電腦、外掛內容或信任狀態改變時，仍須在本機核對。帳號授權、模型額度、進階 Android 工具與專案核准依電腦而異。完整需求與實測範圍見各版發行說明及安裝包。

## 下載與驗證

到 [GitHub Releases](https://github.com/mathersky/PeerTeamCCA/releases) 選擇所需版本。安裝方式與第三方元件授權以該版本 ZIP 隨附的文件為準。

下載後可在 PowerShell 執行下列指令，將結果與發行頁列出的 SHA-256 比對。請將範例檔名換成實際下載的 ZIP。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\下載的安裝包.zip'
```

2.3.0 是協作後端的基準版。
