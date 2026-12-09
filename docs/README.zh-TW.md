# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**面向 AI 程式設計助手的技能：從程式碼層面搜尋、驗證並比較 GitHub 開源專案（函式庫、CLI 工具、MCP 伺服器、架構參考），而不盲目信任 star 數。**

[🇬🇧 English](../README.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | **[🇹🇼 繁體中文](README.zh-TW.md)**

## ✨ 核心能力

- ⚡ **TL;DR 與決策框架：** 快速 5 步工作流程，以及將使用者任務對應到搜尋管道與 GitHub 限定條件的清晰矩陣。
- 🎯 **專案上下文與邊界情況：** 先檢查 manifest；支援指定倉庫（純稽核）、隱私敏感專案與重型相依性情境。
- 🔍 **精選 awesome 目錄與動態搜尋：** 直接連結 10 個核心目錄 + `awesome-<domain>` 搜尋。
- 🧪 **程式碼級篩選：** 檢查 manifest、測試/CI、bus factor、鎖定風險及隱藏陷阱（遙測、`postinstall` 腳本）。
- 🛑 **標準輸出與 HARD STOP：** 輸出確定性對比表（**MVP pick**、**Fallback**、**Defer** + 可選的 runner-ups「Also worth considering」），未獲明確批准禁止安裝、驗證執行及 `--dry-run` 探測。
- 📋 **單倉庫判定：** 為「這個倉庫安全嗎？」類請求提供專用模板（License / Activity / Bus factor / CI / Risks / Production-safe?）。
- 🚀 **更強的觸發詞：** 描述中含顯式觸發短語，減少漏觸發。

## 📖 使用方式

安裝技能後，請助手搜尋或比較開源方案：

```
"找 Python 分散式任務佇列的最佳 OSS"
"這個 GitHub 倉庫能用於生產環境嗎？<URL>"
"比較 Celery vs RQ vs Dramatiq — MVP pick / Fallback / Defer"
"我們應該用哪個自建替代方案來替換 SaaS 儀表板？"
```

助手會：
1. 檢查專案 manifest，避免衝突。
2. 搜尋精選 awesome 目錄 + GitHub。
3. 篩選：bus factor、CI、遙測、`postinstall` 陷阱。
4. 輸出標準化對比表。
5. **STOP** — 未經您明確批准，不會執行安裝。

## 🔍 搜尋策略

技能採用兩層方法：

**第一層：精選目錄（10 個 awesome 清單）**
- [Awesome 元索引](https://github.com/sindresorhus/awesome) — 發現在特定領域的清單
- [MCP 伺服器](https://github.com/punkpeye/awesome-mcp-servers)
- [公開 API](https://github.com/public-apis/public-apis)
- [Build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
- [Python](https://github.com/vinta/awesome-python)
- [Node.js / TS](https://github.com/sindresorhus/awesome-nodejs)
- [Go](https://github.com/avelino/awesome-go)
- [CLI 工具](https://github.com/agarrharr/awesome-cli-apps)
- [Self-hosted / Docker](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [安全](https://github.com/sbilly/awesome-security)

**第二層：定向 GitHub 搜尋**
- 函式庫：`<task> language:<lang> stars:>100`
- MCP 伺服器：`<tool> topic:mcp-server`
- 架構參考：`<domain> stars:>200`
- 利基領域：`awesome-<domain>` 是 **GitHub 倉庫名樣式**（不是 CLI 命令），例如 `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories。或 `topic:awesome <domain>`

## 🛡️ 篩選標準

助手**拒絕**以下候選：
- ❌ 已歸檔 / 無人維護的倉庫
- ❌ 無 CI、無測試或 CI 失敗
- ❌ Bus factor = 1（唯一作者且不活躍）
- ❌ 強制雲端遙測或驗證
- ❌ 可疑的 `postinstall` / 建置腳本
- ❌ 授權條款衝突（如 MIT 專案中使用 GPL）
- ❌ 與硬體不匹配的厚重相依性

助手**檢查**以下檔案��
- ✅ `LICENSE`、`README.md`、`package.json` / `pyproject.toml` / `Cargo.toml`
- ✅ `.github/workflows`（CI 狀態、測試覆蓋率）
- ✅ `CODEOWNERS`（bus factor）
- ✅ 最近 30 天的 commit 紀錄（活躍度）
- ✅ 未關閉 issue（嚴重 bug、功能請求）

**活躍視窗（90 天）：** <30 天 = 活躍 · 30–90 天 = 存疑（選擇前需查核） · 6+ 個月 = **Defer**（非拒絕）

## 📊 輸出格式

助手輸出標準化對比表：

| # | 候選 | 授權條款 | 技術棧 | 活躍度 / CI | 風險 / 隱私 | 結論 |
|---|---|---|---|---|---|---|
| 1 | [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | 最近 commit：2 天前，CI 通過 | 僅本地，無遙測 | **MVP pick** |
| 2 | [owner/repo](https://github.com/owner/repo) | Apache-2.0 | Node 18+ | 最近 commit：1 週前，3 個未關閉的嚴重 issue | 雲端遙測 | Fallback |
| 3 | [owner/repo](https://github.com/owner/repo) | GPL | Go 1.21 | 最近 commit：6 個月前，不活躍 | 授權條款衝突 | **Defer** |
| — | [owner/repo](https://github.com/owner/repo) | [授權條款] | [技術棧] | [活躍度] | [風險] | Also worth considering |

**建議：** "如果 [條件] 則安裝 #1，否則如果 [條件] 則安裝 #2"

對於「這個倉庫安全嗎？」類請求，助手使用**單倉庫判定**模板：

| 訊號 | 結論 |
|---|---|
| License | [SPDX + 一行說明] |
| Activity | [最近 commit、發版頻率] |
| Bus factor | [近 90 天內 n 位貢獻者] |
| CI / 測試 | [workflows、覆蓋率] |
| 關鍵風險 | [遙測、postinstall、鎖定] |
| Production-safe? | **是 / 否 / Defer** + 一行理由 |

**HARD STOP：** 未獲使用者明確批准，禁止安裝、驗證執行及 `--dry-run` 探測。

> **注：** 如果您的代理用戶端處於自動批准（auto-approve）模式，HARD STOP 僅具參考作用 — 強制執行由用戶端的工具權限層（ask/deny）負責。

## ❓ FAQ

**問：沒有合適的 OSS 怎麼辦？**
答：助手會解釋候選被拒絕的原因，並建議最小自實作或經過驗證的 non-OSS/API 替代方案。

**問：可以跳過比較直接安裝最佳候選嗎？**
答：不可以。助手強制執行 HARD STOP — 每條命令執行前必須獲得您的明確批准。

**問：技能離線可用嗎？**
答：不可以。需要網路連線存取 GitHub 與精選目錄。

**問：可以自訂 awesome 目錄清單嗎？**
答：可以。編輯 `skills/find-github-oss/SKILL.md` 新增或移除目錄 URL 或搜尋限定條件。

## 🚀 安裝

本地安裝到目前專案（推薦）：

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 🤝 貢獻

- 透過 [GitHub Issues](https://github.com/retvil/find-github-oss/issues) 回報 bug / 功能請求
- 向 `docs/README.<lang>.md` 與 `docs/CHANGELOG.<lang>.md` 貢獻翻譯
- 推薦新的 awesome 目錄或篩選標準

## 💖 作者與支持

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 授權條款

MIT
