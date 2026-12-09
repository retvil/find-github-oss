# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**スター数に頼らず、GitHub上のOSS（ライブラリ、CLIツール、MCPサーバー、アーキテクチャ参照）を検索・検証・比較するエージェントスキル。**

[🇬🇧 English](../README.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | **[🇯🇵 日本語](README.ja.md)** | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ 主な機能

- ⚡ **TL;DR と Decision Framework:** 5ステップの高速workflowと、ユーザータスクを検索チャネルとGitHub修飾子にマップする明確なマトリクス。
- 🎯 **プロジェクトコンテキストと Edge Cases:** まずマニフェストを確認; 指定リポジトリ（vetting-only）、プライバシー重視プロジェクト、重い依存関係を処理。
- 🔍 **厳選 awesome リストと動的検索:** 主要10カタログへの直接リンク + `awesome-<domain>` 検索。
- 🧪 **コードレベルでの検証:** マニフェスト、テスト/CI、バス係数、ロックイン、隠れた罠（テレメトリ、`postinstall` スクリプト）を調べます。
- 🛑 **標準化された出力と HARD STOP:** 決定的な比較表（**MVP pick**、**Fallback**、**Defer** + 任意の runner-ups「Also worth considering」）を出力し、明示的な承認なしにインストール、検証実行、`--dry-run` プローブをブロックします。
- 📋 **単一リポジトリ判定:** 「このリポジトリは安全？」というリクエストに特化したテンプレート（License / Activity / Bus factor / CI / Risks / Production-safe?）。
- 🚀 **トリガーをより顕在化:** 説明文に明示的なトリガーフレーズを含め、トリガー不足を削減。

## 📖 使い方

スキルをインストールし、エージェントに OSS ソリューションの検索と比較を依頼してください:

```
"Python用の分散タスクキューに最適なOSSをさがして"
"この GitHub リポジトリは本番環境で安全？<URL>"
"Celery vs RQ vs Dramatiq を比較 — MVP pick / Fallback / Defer"
"自社の SaaS ダッシュボードのセルフホスト代替としてどれを使うべき?"
```

エージェントの動作:
1. プロジェクトのマニフェストを確認し、競合を避けます。
2. 厳選 awesome リスト + GitHub で検索します。
3. 検証: バス係数、CI、テレメトリ、`postinstall` の罠。
4. 標準化された比較表を出力します。
5. **STOP** — 明示的な承認なしにインストールしません。

## 🔍 検索戦略

このスキルは2層のアプローチを使います:

**Tier 1: 厳選カタログ（awesome リスト10本）**
- [Awesome メタインデックス](https://github.com/sindresorhus/awesome) — ドメイン別のリストを発見
- [MCP サーバー](https://github.com/punkpeye/awesome-mcp-servers)
- [パブリック API](https://github.com/public-apis/public-apis)
- [Build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
- [Python](https://github.com/vinta/awesome-python)
- [Node.js / TS](https://github.com/sindresorhus/awesome-nodejs)
- [Go](https://github.com/avelino/awesome-go)
- [CLI ツール](https://github.com/agarrharr/awesome-cli-apps)
- [セルフホスト / Docker](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [セキュリティ](https://github.com/sbilly/awesome-security)

**Tier 2: 狙いGitHub検索**
- ライブラリ: `<task> language:<lang> stars:>100`
- MCP サーバー: `<tool> topic:mcp-server`
- アーキテクチャ参照: `<domain> stars:>200`
- ニッチドメイン: `awesome-<domain>` は **GitHubのリポジトリ名パターン**（CLIコマンドではありません）。例: `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories。または `topic:awesome <domain>`

## 🛡️ 検証基準

エージェントは次の候補を**却下**します:
- ❌ アーカイブ済み / メンテナンスされていないリポジトリ
- ❌ CI なし、テストなし、または CI 失敗
- ❌ バス係数 = 1（単一の非活動作者）
- ❌ 必須のクラウドテレメトリや認証
- ❌ 疑わしい `postinstall` / ビルドスクリプト
- ❌ ライセンス競合（例: MIT プロジェクト内の GPL）
- ❌ ハードウェアに合わない重い依存関係

エージェントが**検証**するもの:
- ✅ `LICENSE`、`README.md`、`package.json` / `pyproject.toml` / `Cargo.toml`
- ✅ `.github/workflows`（CI 状態、テストカバレッジ）
- ✅ `CODEOWNERS`（バス係数）
- ✅ 直近30日間のコミット（活動状況）
- ✅ 未解決 issue（重大なバグ、機能要望）

**活動ウィンドウ（90日）:** 30日未満 = アクティブ · 30–90日 = 怪しい（選択前に確認） · 6ヶ月以上 = **Defer**（拒否ではない）

## 📊 出力形式

エージェントは標準化された比較表を出力します:

| # | 候補 | ライセンス | スタン | 活動状況 / CI | リスク / プライバシー | 結論 |
|---|---|---|---|---|---|---|
| 1 | [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | 最終コミット: 2日前、CI 成功 | ローカルのみ、テレメトリなし | **MVP pick** |
| 2 | [owner/repo](https://github.com/owner/repo) | Apache-2.0 | Node 18+ | 最終コミット: 1週間前、未解決の重大 issue 3件 | クラウドテレメトリ | Fallback |
| 3 | [owner/repo](https://github.com/owner/repo) | GPL | Go 1.21 | 最終コミット: 6ヶ月前、非活動 | ライセンス競合 | **Defer** |
| — | [owner/repo](https://github.com/owner/repo) | [ライセンス] | [スタック] | [活動状況] | [リスク] | Also worth considering |

**推奨:** 「[条件] の場合は #1 をインストール、そうでなければ [条件] の場合は #2」

「この 1 つのリポジトリは安全か?」というリクエストでは、**単一リポジトリ判定**テンプレートを使います:

| シグナル | 判定 |
|---|---|
| License | [SPDX + 1行の注] |
| Activity | [最終コミット、リリース頻度] |
| Bus factor | [直近 90日間のコントリビュータ数 n] |
| CI / テスト | [ワークフロー、カバレッジ] |
| 主なリスク | [テレメトリ、postinstall、ロックイン] |
| Production-safe? | **Yes / No / Defer** + 1行の理由 |

**HARD STOP:** ユーザーの明示的な承認なしに、インストール・検証実行・`--dry-run` プローブは行いません。

> **注:** エージェントクライアントが自動承認（auto-approve）モードで動作している場合、HARD STOP は助言のみであり、強制力はクライアント側のツール権限レイヤー（ask/deny）に属します。

## ❓ FAQ

**Q: OSS が要件に合わない場合はどうする？**
A: エージェントは候補が却下された理由を説明し、最小限のカスタム実装または検証済み non-OSS/API の代替を提案します。

**Q: 比較を飛ばして最上位候補をすぐインストールできる？**
A: いいえ。エージェントは HARD STOP を強制します — 各コマンド実行前に明示的な承認が必要です。

**Q: スキルはオフラインで動作する？**
A: いいえ。GitHub と厳選カタログへのネットワークアクセスが必要です。

**Q: awesome リストのカタログをカスタマイズできる？**
A: はい。`skills/find-github-oss/SKILL.md` を編集して、カタログ URL や検索修飾子の追加/削除を行えます。

## 🚀 インストール

プロジェクトローカル（推奨）:

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 🤝 貢献

- バグ / 機能要望は [GitHub Issues](https://github.com/retvil/find-github-oss/issues) で
- 翻訳は `docs/README.<lang>.md` と `docs/CHANGELOG.<lang>.md` に貢献
- 新しい awesome リストカタログや検証基準の提案

## 💖 作者とサポート

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 ライセンス

MIT
