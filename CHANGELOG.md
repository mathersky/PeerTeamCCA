# Peer-Team Windows 版本紀錄

更新至 2026-12-13。版本號排列與 GitHub 補登日期可能不同。日常安裝請使用 [最新穩定版](https://github.com/mathersky/PeerTeamCCA/releases/latest)。版本連結提供當版的下載與校驗資訊。

| 版本與下載 | 變更重點 |
| --- | --- |
| [2.7.1](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.7.1) | 2026-12-13。修正 2.7.0 在非 Git 目錄無法停用的問題。依對話與原主題核對，保留在途工作收束。支援「幫我轉成 Codex 模式」。原專案重新啟用仍查驗工作樹。195 項回歸與 30 個切換方向通過。沿用整合外掛 2.5.1，可用內建更新或移除工具回復。 |
| [2.7.0](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.7.0) | 2026-12-13。從 2.6.0 升級。修正切換後會話與主題不同步、原設計無法接回。原生與五種模式可在同一對話雙向切換。保留進度、設定與各組審查紀錄，等待中的指令可被取代。185 項回歸及 30 個方向通過。沿用 2.5.1 外掛。外部服務仍須驗證。可用內建更新升級，必要時用移除工具回復。 |
| [2.6.0](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.6.0) | 2026-12-13。從 2.5.1 升級。固定未變的整合版本，保留 Hook 信任。首次安裝可在本機核對四項 Hook，自動準備 Android 工具與服務，新增 GitHub 更新、客戶端診斷與同系列模型跟隨。原生預設、既有主題及固定值保留。172 項回歸通過，移除可回到前版。外部帳號仍須登入。 |
| [2.5.1](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.5.1) | 修正 2.3.3 至 2.3.9 升級時由外部自訂規則引起的誤報。加入從 2.5.0 更新的支援，補上 GitHub 下載與驗證說明。 |
| [2.5.0](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.5.0) | 新對話預設使用原生 Codex。協作按需啟用，工程知識可獨立保存，支援模型探索、主控台及 Android 任務延後。舊版升級相容性修正見 2.5.1。 |
| [2.4.2](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.4.2) | 整合 Android REA 工具鏈、核准範圍內的 MCP、索引、呼叫圖與檢查點。部分功能需另備 SDK、模擬器與其他工具。 |
| [2.4.1](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.4.1) | 雙架構師歷史分支。加入六個本機入口和共用專案白名單。MCP-Fix 改善桌面登錄及握手。此分支與目前核心的升級路徑分開。 |
| [2.4.0](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.4.0) | 核心正式版。改善席位額度追蹤、會話切換、撤回與中斷恢復。獨立部署的遠端 Gateway 另行管理。 |
| [2.4.0-RC12](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.4.0-RC12) | 雙架構師歷史預發行版。支援設計複核與工作交接，是舊雙架構師 2.4.1 的前身。 |
| [2.3.13](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.13) | 角色與驗收規則開始記錄版本。原始檔名保留 candidate，與實際安裝的 63 個項目相符，以預發行版保存。 |
| [2.3.12](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.12) | 改善 SOLO 明確指令、協作階段切換、工程知識與續作。 |
| [2.3.11-rc.3](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.11-rc.3) | 驗證隔離的 Astra、Sol 設計派工。需相容客戶端及帳戶授權。 |
| [2.3.11-rc.2](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.11-rc.2) | 調整 Astra、Sol 的獨立設計分工及候選版升級。 |
| [2.3.11-rc.1](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.11-rc.1) | 加入 GPTDESIGN 入口、模型政策與觸發模式檢查。 |
| [2.3.10](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.10) | 完善 Codex 工作流程註冊、自訂設定目錄及 Hook 的 UTF-8 輸入。 |
| [2.3.9](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.9) | 重用核對過的設計上下文，保護派工及驗收證據。 |
| [2.3.8](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.8) | 只更新目前設計輪次中仍待回覆的工作。 |
| [2.3.7](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.7) | 透過標準輸入傳送已核對的派工內容。 |
| [2.3.6](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.6) | 加入可選的記憶體暫存區，減少不必要的狀態寫入。 |
| [2.3.5](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.5) | 保存設計證據並修正可選的修訂流程。 |
| [2.3.4](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.4) | 加強設計驗證與 Windows 版本升級處理。 |
| [2.3.3](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.3) | 加入執行模式與獨立設計關卡，沿用內附 Python。 |
| [2.3.2](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.2) | 加入 Windows 雙擊安裝、內附執行環境與還原。 |
| [2.3.1](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.1) | 加入實作前一致同意的設計流程、密封表決及重複修訂檢查。 |
| [2.3.0](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.3.0) | 此發行庫記載的協作後端基準版。 |
| [2.1.0](https://github.com/mathersky/PeerTeamCCA/releases/tag/v2.1.0) | 早期 Windows 三方協作工具、橋接腳本與測試，需另備執行環境。 |

2.3.11 目前保存三個 RC。雙架構師舊分支的 2.4.0-RC12 和 2.4.1 公開封存包移除了私人資料夾識別碼，舊式指定資料夾的發布與回執功能已不可用。這些封存包只供歷史比對。
