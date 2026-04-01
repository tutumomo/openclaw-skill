# OpenClaw Agent Skill 🦞 (v2026.3.31+)

[English](README.md) | 繁體中文

這是一套完整的 **Agent Skill (智能體技能)**，用於安裝、配置、運維及排障 [OpenClaw](https://github.com/openclaw/openclaw) —— 一個自託管的多通道 AI Agent 網關。

## 這是什麼？

這是一個專為 AI 編程助手（如 Claude + Antigravity）設計的 Agent Skill。安裝後，AI 助手將獲得 OpenClaw 的深度知識，能協助您完成：

- 🔧 **安裝與升級** — 安裝、升級或遷移 OpenClaw。
- ⚙️ **配置管理** — 編輯 `openclaw.json`、設置模型、管理密鑰及 JSON5 註解。
- 📡 **頻道管理** — 配置 WhatsApp、Telegram、Discord、Slack 等 20+ 個通訊頻道。
- 🚀 **Gateway 運維** — 啟動、停止、重啟、健康檢查、遠端存取。
- 🤖 **多 Agent 路由** — 配置多個 Agent，隔離工作區與對話。
- 🔒 **安全加固** — 審計、存取控制、裝置認證與沙盒管理 (v2026.3.31)。
- 🔍 **故障排查** — 診斷及修復 CLI 與 Gateway 的常見錯誤。

## Skill 結構

```
OpenClaw-Skill/
├── SKILL.md                     # 主入口（核心工作流、指令速查、故障標記表）
└── references/
    ├── multi_node_sync_guide.md # [NEW] 2026.3.31 跨平台同步與安全標準化指南
    ├── config_reference.md      # [UPDATED] 配置欄位全手冊（含沙盒、裝置認證）
    ├── architecture.md          # Gateway 架構、WebSocket 協議、配對不變量
    ├── agent_runtime.md         # Agent 執行時、引導文件、Agent Loop、Hooks
    ├── channels.md              # 20+ 個頻道配置指南（WhatsApp、Telegram 等）
    ├── gateway_ops.md           # Gateway 運維、系統服務管理
    ├── memory.md                # 記憶系統、向量搜索、混合搜尋
    ├── model_failover.md        # 模型故障轉移、OAuth 認證、冷卻策略
    ├── safety.md                # 認證、存取控制、加固基準
    └── ... (共 52 個參考文件)
```

**總計約 5,600+ 行** 結構化參考文件，覆蓋 OpenClaw 所有的核心功能。

## 安裝方法

### Antigravity (Claude) 用戶

將 Skill 資料夾複製到 Antigravity 的 skills 目錄：

```bash
# 複製到您的 skills 目錄
cp -r OpenClaw-Skill ~/.gemini/antigravity/skills/openclaw
```

安裝後，當您提到 OpenClaw 相關任務時，Skill 將自動觸發。

## 🤖 智能體標準化提示詞 (AI Assistant Prompt)

如果您在多台機器上使用 OpenClaw，可以將以下指令貼給您的 AI 助手（如 Antigravity 或 ChatGPT），讓它自動幫您完成 2026 安全對齊：

```markdown
你現在是一名具備 `openclaw-skill` 專業知識的維修 AI。請根據 2026.3.31 安全標準對這台節點執行「安全對齊手術」：
1. 📖 **讀取手冊**：查閱 `openclaw-skill/references/config_reference.md` 了解最新規範。
2. 🏥 **深度診斷**：執行 `openclaw doctor` 找出所有 Security Errors。
3. 🔒 **安全加固 (Standard-B)**：
   - 設置 `gateway.controlUi.dangerouslyDisableDeviceAuth` 為 `false`。
   - 設置全局沙盒：`agents.defaults.sandbox: { "mode": "non-main" }`。
   - 修正所有 Agent 的 `skills` 為 2026 陣列格式。
4. ✅ **驗證回報**：執行 `openclaw config validate` 並回報防禦等級。
```

### 其他 AI 助手

`SKILL.md` 和 `references/` 中的結構化文件可以適配到任何支持 Skill/知識注入的 AI 助手。

## 使用範例

安裝後，直接使用自然語言提問即可：

| 提問範例 | AI 的操作 |
|---|---|
| "幫我升級 OpenClaw" | 執行 `npm install -g openclaw@latest`、`openclaw doctor`、重啟 Gateway、驗證狀態 |
| "配置一個 Telegram Bot" | 引導創建 Bot、設置 Token、寫入配置並驗證連線 |
| "Gateway 沒有回應" | 執行診斷梯子：status → logs → doctor → channels probe |
| "加固我的安全配置" | 執行安全審計、應用加固基準、修復權限與沙盒設置 |
| "添加第二個 Agent 用於工作" | 創建 Agent、設置工作空間、配置 Bindings、重啟 |
| "EADDRINUSE 錯誤" | 識別埠位衝突，執行 `openclaw gateway --force` 或更改端口 |

## 關鍵指令快速參考

```bash
# 狀態與健康檢查
openclaw status                    # 總體狀態
openclaw gateway status            # Gateway 守護進程狀態
openclaw doctor                    # 深度診斷問題
openclaw channels status --probe   # 頻道健康檢查

# Gateway 管理
openclaw gateway install           # 安裝為系統服務
openclaw gateway start/stop/restart

# 配置與安全
openclaw config get <path>         # 讀取配置
openclaw config set <path> <value> # 設置配置
openclaw configure                 # 交互式向導
openclaw security audit --fix      # 自動修復安全性問題
```

## 文檔來源

本 Skill 基於 [OpenClaw 官方文件](https://docs.openclaw.ai/) 與 2026.3.31 安全標準構建。

---

## 許可證

本 Skill 免費提供給 AI 助手使用。OpenClaw 本身採用 [MIT 許可證](https://github.com/openclaw/openclaw/blob/main/LICENSE)。

## 貢獻

歡迎 Issue 和 PR！如果 OpenClaw 發佈了新功能或變更，請隨時更新 references 文件。
