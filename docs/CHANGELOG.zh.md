# 📋 更新日志

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

[🇬🇧 English](../CHANGELOG.md) | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | **[🇨🇳 中文](CHANGELOG.zh.md)** | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🚀 [0.4.0] - 2026-12-09

### ✨ 新增与改进

- 📋 **单仓库判定模板** — 为「这个仓库安全吗？」类请求提供专用结构（License / Activity / Bus factor / CI / Risks / Production-safe?），不再需要为一个仓库即兴拼凑三候选对比表。
- 🚀 **更强的触发词** — 描述中纳入显式触发短语（「这个仓库能上生产吗？」「比较 3 个 OSS 选项」「SaaS 工具的最佳自建替代」），减少漏触发。
- 🧩 **备选候选（runner-ups）** — 输出模板允许在用户想要更宽视野时追加 1–2 行标注「Also worth considering」（非强制 Defer）。
- 📖 **WHY 而非硬性上限** — 4–5 处硬性 caps/MUST 改写为说明性依据；HARD STOP 保持为唯一受益于强调的安全门禁。

## 🚀 [0.3.0] - 2026-12-09

### ✨ 新增与改进

- 🎯 **SKILL ↔ docs 一致性:** 在 SKILL.md 与全部 12 个 README 中统一「6 个月以上不活跃 = Defer（非拒绝）」结论，并引入 90 天活跃窗口。
- 🔍 **利基搜索澄清:** 说明 `awesome-<domain>` 是 GitHub 仓库名模式，并给出具体搜索示例。
- 🛡️ **自动批准说明:** 在自动批准（auto-approve）客户端中，HARD STOP 仅起提示作用；强制执行由客户端的工具权限层负责。

## 🚀 [0.2.0] - 2026-12-09

### ✨ 新增与改进

- ⚡ 新增 `TL;DR` 与 `Decision Framework`。
- 🛡️ 第 5 步升级为 `HARD STOP`（禁止验证性运行与 `--dry-run`）。
- 🧩 新增边界情况与标准化对比表。

## [0.1.5] - 2026-12-09
- 🌍 完整的 12 语言 README 和 CHANGELOG 翻译。
- 📚 扩展的 awesome 列表目录 + 动态 `awesome-<domain>` 搜索（v0.1.4）。
- 🧩 项目清单检查、bus-factor 与锁定评估（v0.1.3）。

## [0.1.4] - 2026-12-09
- 📚 扩展的 awesome 列表目录 + 动态 `awesome-<domain>` 搜索。

## [0.1.3] - 2026-12-09
- 🧩 项目清单检查、bus-factor 与锁定评估、表格示例行。

## [0.1.2] - 2026-12-09
- 🔗 目录直接链接，tests/CI 与 `postinstall` 检查，对比表。

## [0.1.1] - 2026-12-09
- 🎯 `When to Use This Skill`，搜索限定词，`When Nothing Fits`。

## [0.1.0] - 2026-12-09
- 🎉 `find-github-oss` 首个版本。
