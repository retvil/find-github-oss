# 📋 更新日誌

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

[🇬🇧 English](../CHANGELOG.md) | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | **[🇹🇼 繁體中文](CHANGELOG.zh-TW.md)**

## 🚀 [0.4.0] - 2026-12-09

### ✨ 新增與改進

- 📋 **單倉庫判定模板** — 為「這個倉庫安全嗎？」類請求提供專用結構（License / Activity / Bus factor / CI / Risks / Production-safe?），不再需要為單一倉庫即興拼湊三候選對比表。
- 🚀 **更強的觸發詞** — 描述中納入顯式觸發短語（「這個倉庫能上生產嗎？」「比較 3 個 OSS 選項」「SaaS 工具的最佳自建替代」），減少漏觸發。
- 🧩 **備選候選（runner-ups）** — 輸出模板允許在使用者想要更寬視野時追加 1–2 行標註「Also worth considering」（非強制 Defer）。
- 📖 **WHY 而非硬性上限** — 4–5 處硬性 caps/MUST 改寫為說明性依據；HARD STOP 保持為唯一受益於強調的安全閘門。

## 🚀 [0.3.0] - 2026-12-09

### ✨ 新增與改進

- 🎯 **SKILL ↔ docs 一致性:** 在 SKILL.md 與全部 12 個 README 中統一「6 個月以上不活躍 = Defer（非拒絕）」結論，並引入 90 天活躍視窗。
- 🔍 **利基搜尋澄清:** 說明 `awesome-<domain>` 是 GitHub 倉庫名樣式，並給出具體搜尋範例。
- 🛡️ **自動批准說明:** 在自動批准（auto-approve）用戶端中，HARD STOP 僅具參考作用；強制執行由用戶端的工具權限層負責。

## 🚀 [0.2.0] - 2026-12-09

### ✨ 新增與改進

- ⚡ 新增 `TL;DR` 與 `Decision Framework`。
- 🛡️ 第 5 步升級為 `HARD STOP`（禁止驗證性執行與 `--dry-run`）。
- 🧩 新增邊界情況與標準化對比表。

## [0.1.5] - 2026-12-09
- 🌍 完整的 12 語言 README 和 CHANGELOG 翻譯。
- 📚 擴展的 awesome 列表目錄 + 動態 `awesome-<domain>` 搜尋（v0.1.4）。
- 🧩 專案清單檢查、bus-factor 與鎖定評估（v0.1.3）。

## [0.1.4] - 2026-12-09
- 📚 擴展的 awesome 列表目錄 + 動態 `awesome-<domain>` 搜尋。

## [0.1.3] - 2026-12-09
- 🧩 專案清單檢查、bus-factor 與鎖定評估、表格範例行。

## [0.1.2] - 2026-12-09
- 🔗 目錄直接連結，tests/CI 與 `postinstall` 檢查，對比表。

## [0.1.1] - 2026-12-09
- 🎯 `When to Use This Skill`，搜尋限定詞，`When Nothing Fits`。

## [0.1.0] - 2026-12-09
- 🎉 `find-github-oss` 首個版本。
