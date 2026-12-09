# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**面向 AI 编程助手的技能：从代码层面搜索、验证并对比 GitHub 开源项目（库、CLI 工具、MCP 服务器、架构参考），而不盲目信任 star 数。**

[🇬🇧 English](../README.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | **[🇨🇳 中文](README.zh.md)** | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ 核心能力

- ⚡ **TL;DR 与决策框架：** 快速 5 步工作流，以及将用户任务映射到搜索渠道与 GitHub 限定条件的清晰矩阵。
- 🎯 **项目上下文与边界情况：** 先检查 manifest；支持指定仓库（仅审计）、隐私敏感项目与重型依赖场景。
- 🔍 **精选 awesome 目录与动态搜索：** 直接链接 10 个核心目录 + `awesome-<domain>` 搜索。
- 🧪 **代码级筛选：** 检查 manifest、测试/CI、bus factor、锁定风险及隐藏陷阱（遥测、`postinstall` 脚本）。
- 🛑 **标准输出与 HARD STOP：** 输出确定性对比表（**MVP pick**、**Fallback**、**Defer** + 可选的 runner-ups「Also worth considering」），未获明确批准禁止安装、验证运行及 `--dry-run` 探测。
- 📋 **单仓库判定：** 为「这个仓库安全吗？」类请求提供专用模板（License / Activity / Bus factor / CI / Risks / Production-safe?）。
- 🚀 **更强的触发词：** 描述中含显式触发短语，减少漏触发。

## 📖 使用方式

安装技能后，让助手搜索或对比开源方案：

```
"找 Python 分布式任务队列的最佳 OSS"
"这个 GitHub 仓库能用于生产环境吗？<URL>"
"对比 Celery vs RQ vs Dramatiq — MVP pick / Fallback / Defer"
"我们应该用哪个自建替代方案来替换 SaaS 仪表盘？"
```

助手会：
1. 检查项目 manifest，避免冲突。
2. 搜索精选 awesome 目录 + GitHub。
3. 筛选：bus factor、CI、遥测、`postinstall` 陷阱。
4. 输出标准化对比表。
5. **STOP** — 未经您明确批准，不会执行安装。

## 🔍 搜索策略

技能采用两层方法：

**第一层：精选目录（10 个 awesome 列表）**
- [Awesome 元索引](https://github.com/sindresorhus/awesome) — 发现领域专属列表
- [MCP 服务器](https://github.com/punkpeye/awesome-mcp-servers)
- [公开 API](https://github.com/public-apis/public-apis)
- [Build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
- [Python](https://github.com/vinta/awesome-python)
- [Node.js / TS](https://github.com/sindresorhus/awesome-nodejs)
- [Go](https://github.com/avelino/awesome-go)
- [CLI 工具](https://github.com/agarrharr/awesome-cli-apps)
- [Self-hosted / Docker](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [安全](https://github.com/sbilly/awesome-security)

**第二层：定向 GitHub 搜索**
- 库：`<task> language:<lang> stars:>100`
- MCP 服务器：`<tool> topic:mcp-server`
- 架构参考：`<domain> stars:>200`
- 利基领域：`awesome-<domain>` 是 **GitHub 仓库名模式**（不是 CLI 命令），例如 `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories。或 `topic:awesome <domain>`

## 🛡️ 筛选标准

助手**拒绝**以下候选：
- ❌ 已归档 / 无人维护的仓库
- ❌ 无 CI、无测试或 CI 失败
- ❌ Bus factor = 1（唯一作者且不活跃）
- ❌ 强制云遥测或鉴权
- ❌ 可疑的 `postinstall` / 构建脚本
- ❌ 许可证冲突（如 MIT 项目中使用 GPL）
- ❌ 与硬件不匹配的重型依赖

助手**检查**以下文件：
- ✅ `LICENSE`、`README.md`、`package.json` / `pyproject.toml` / `Cargo.toml`
- ✅ `.github/workflows`（CI 状态、测试覆盖率）
- ✅ `CODEOWNERS`（bus factor）
- ✅ 最近 30 天提交记录（活跃度）
- ✅ 未关闭 issue（严重 bug、功能请求）

**活跃窗口（90 天）：** <30 天 = 活跃 · 30–90 天 = 存疑（选择前需核实） · 6+ 个月 = **Defer**（非拒绝）

## 📊 输出格式

助手输出标准化对比表：

| # | 候选 | 许可证 | 技术栈 | 活跃度 / CI | 风险 / 隐私 | 结论 |
|---|---|---|---|---|---|---|
| 1 | [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | 最近提交：2 天前，CI 通过 | 仅本地，无遥测 | **MVP pick** |
| 2 | [owner/repo](https://github.com/owner/repo) | Apache-2.0 | Node 18+ | 最近提交：1 周前，3 个未关闭的严重 issue | 云遥测 | Fallback |
| 3 | [owner/repo](https://github.com/owner/repo) | GPL | Go 1.21 | 最近提交：6 个月前，不活跃 | 许可证冲突 | **Defer** |
| — | [owner/repo](https://github.com/owner/repo) | [许可证] | [技术栈] | [活跃度] | [风险] | Also worth considering |

**建议：** "如果 [条件] 则安装 #1，否则如果 [条件] 则安装 #2"

对于「这个仓库安全吗？」类请求，助手使用**单仓库判定**模板：

| 信号 | 结论 |
|---|---|
| License | [SPDX + 一行说明] |
| Activity | [最近提交、发版频率] |
| Bus factor | [近 90 天内 n 位贡献者] |
| CI / 测试 | [workflows、覆盖率] |
| 关键风险 | [遥测、postinstall、锁定] |
| Production-safe? | **是 / 否 / Defer** + 一行理由 |

**HARD STOP：** 未获用户明确批准，禁止安装、验证运行及 `--dry-run` 探测。

> **注：** 如果您的代理客户端处于自动批准（auto-approve）模式，HARD STOP 仅起提示作用 — 强制执行由客户端的工具权限层（ask/deny）负责。

## ❓ FAQ

**问：没有合适的 OSS 怎么办？**
答：助手会解释候选被拒绝的原因，并建议最小自研实现或经过验证的 non-OSS/API 替代方案。

**问：可以跳过对比直接安装最优候选吗？**
答：不可以。助手强制执行 HARD STOP — 每条命令执行前必须获得您的明确批准。

**问：技能离线可用吗？**
答：不可以。需要联网访问 GitHub 与精选目录。

**问：可以自定义 awesome 目录列表吗？**
答：可以。编辑 `skills/find-github-oss/SKILL.md` 添加或移除目录 URL 或搜索限定条件。

## 🚀 安装

本地安装到当前项目（推荐）：

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 🤝 贡献

- 通过 [GitHub Issues](https://github.com/retvil/find-github-oss/issues) 报告 bug / 功能请求
- 向 `docs/README.<lang>.md` 与 `docs/CHANGELOG.<lang>.md` 贡献翻译
- 推荐新的 awesome 目录或筛选标准

## 💖 作者与支持

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 许可证

MIT
