# 🦞 OpenClaw 2026.3.31 跨平台標準化同步手冊 (Multi-Node Sync Guide)

本指南旨在協助您在 **macOS**, **WSL**, 與 **Windows** 的 6 台節點上，快速實現 **Standard-B** 安全對齊與配置標準化。

---

## 🛠️ 第一階段：基礎設施準備

在每台節點上，請優先完成以下操作：

1.  **引擎更新**：
    ```bash
    npm install -g openclaw@latest
    ```
2.  **技能庫更新** (更新包含安全規範的 `openclaw-skill`)：
    ```bash
    cd [你的技能所在路徑]/openclaw-skill
    git pull origin main
    ```
3.  **確認環境變數** (尤其在 ASUS/伺服器節點)：
    確保已配置 `OPENCLAW_STATE_DIR` 或 `OPENCLAW_CONFIG_PATH`，防止 AI 編輯到錯誤的家目錄設定。

---

## 💬 第二階段：標準化 AI 提示詞 (Standard Prompt)

將以下指令直接貼給該節點的 **編程 AI** 或 **智能體**：

```markdown
你現在是一名具備 `openclaw-skill` 專業知識的維修 AI。請根據 2026.3.31 安全標準對這台節點執行「安全對齊手術」：

1. 📖 **讀取手冊**：查閱 `openclaw-skill/references/config_reference.md` 了解最新規範。
2. 🏥 **深度診斷**：執行 `openclaw doctor` 找出所有 Security Errors 與標記為「DANGEROUS」的配置。
3. 🔒 **安全加固 (Standard-B)**：
   - 設置 `gateway.controlUi.dangerouslyDisableDeviceAuth` 為 `false`。
   - 設置全局沙盒：`agents.defaults.sandbox: { "mode": "non-main" }`。
   - 修正所有 Agent 的 `skills` 為 2026 陣列格式。
4. 🏗️ **路徑修正**：偵測當前 OS (macOS/WSL/Windows)，確保 Config Manager 解析實體檔案路徑正確。
5. ✅ **驗證回報**：執行 `openclaw config validate`，完成後摘要回報防禦等級提高狀況。
```

---

## 🚧 第三階段：跨平台踩坑指南

| 平台 | 注意事項 (AI 應對方式) |
| :--- | :--- |
| **macOS** | 注意 `LaunchAgents` 服務權限。重啟 Gateway 需使用 `openclaw gateway restart`。 |
| **WSL** | **最常見坑點**：AI 可能會混淆 `/mnt/c/Users` 與 `~/.openclaw`。請確保它使用 `openclaw config file` 定位。 |
| **Windows** | 確保 `openclaw-ez-control` 的 `start_windows.bat` 使用的是正確的 Python venv 路徑。 |

---

## 🔒 第四階段：硬件指紋註冊 (Device Enrollment)

當 AI 完成加固並重啟 Gateway 後：

1.  **開啟瀏覽器**：訪問該節點的 Dashboard 地址。
2.  **獲取認證**：Dashboard 會提示「未授權裝置」，此時：
    *   檢查該節點的 **終端機輸出**。
    *   或者檢查您的 **Telegram Bot**。
    *   會收到一個 6 位數的一次性代碼 (OTP)。
3.  **綁定裝置**：輸入代碼後，該瀏覽器會被鎖定為「受信任裝置」。

---

## 🏁 最終檢驗清單 (Checklist)

- [ ] `openclaw doctor` 回報 **"Config valid"**。
- [ ] 儀表板登入時，左下角安全燈號顯示 **"Standard-B"**。
- [ ] 切換 `mini` 系列小模型時，`logs` 顯示 `[Sandbox] Isolation Active`。

---
> [!TIP]
> 建議先在 **ASUS 核心節點** 執行成功後，再推廣至其他 5 台設備，確保您的 Prompt 被 AI 精確理解。
