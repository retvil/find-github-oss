# 📋 変更履歴

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

[🇬🇧 English](../CHANGELOG.md) | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | [🇫🇷 Français](CHANGELOG.fr.md) | [🇪🇸 Español](CHANGELOG.es.md) | **[🇯🇵 日本語](CHANGELOG.ja.md)** | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🚀 [0.4.0] - 2026-12-09

### ✨ 追加・改善

- 📋 **単一リポジトリ判定テンプレート** — 「このリポジトリは安全？」というリクエストに特化した License / Activity / Bus factor / CI / Risks / Production-safe? の定型を追加; 1つのリポジトリのために3候補の表を即興で作ることはなくなった。
- 🚀 **トリガーをより顕在化** — 説明文に明示的なトリガーフレーズ（「このリポジトリは本番で安全？」「X用のOSS 3候補を比較」「SaaS ツールの最適なセルフホスト代替」）を含め、トリガー不足を削減。
- 🧩 **ラナーアップ（次点候補）** — 出力テンプレートで、3候補より広い視点が必要な場合に1〜2行の「Also worth considering」行（強制 Defer ではない）を許可。
- 📖 **WHY 優先で caps は使わない** — 4〜5箇所の硬直的な caps/MUST を根拠づけに書き換え; HARD STOP は強調から本当に恩恵を受ける唯一の安全ゲートとして維持。

## 🚀 [0.3.0] - 2026-12-09

### ✨ 追加・改善

- 🎯 **SKILL ↔ docs の整合性:** 「6ヶ月以上非活動 = Defer（却下ではない）」の結論を SKILL.md と全12 README で統一し、90日間の活動ウィンドウを導入。
- 🔍 **ニッチ検索の明確化:** `awesome-<domain>` が GitHub リポジトリ名パターンであることを、具体的な検索例とともに説明。
- 🛡️ **Auto-approve への注記:** HARD STOP は auto-approve クライアントでは助言のみ（advisory-only）として明記。強制力はクライアントのツール権限レイヤーが担う。

## 🚀 [0.2.0] - 2026-12-09

### ✨ 追加・改善

- ⚡ `TL;DR` と `Decision Framework` を追加。
- 🛡️ ステップ5を `HARD STOP` に強化（`--dry-run` 等も禁止）。
- 🧩 Edge Cases と標準比較表を追加。

## [0.1.5] - 2026-12-09
- 🌍 README と CHANGELOG の全12言語翻訳。
- 📚 awesome-リストカタログの拡張 + ダイナミックな `awesome-<domain>` 検索（v0.1.4）。
- 🧩 プロジェクトマニフェストのチェック、bus-factor と lock-in の評価（v0.1.3）。

## [0.1.4] - 2026-12-09
- 📚 awesome-リストカタログの拡張 + ダイナミックな `awesome-<domain>` 検索。

## [0.1.3] - 2026-12-09
- 🧩 プロジェクトマニフェストのチェック、bus-factor と lock-in の評価、表の例行的追加。

## [0.1.2] - 2026-12-09
- 🔗 カタログへの直接 URL、tests/CI 及び `postinstall` チェック、比較表。

## [0.1.1] - 2026-12-09
- 🎯 `When to Use This Skill`、検索クオリファイア、`When Nothing Fits`。

## [0.1.0] - 2026-12-09
- 🎉 `find-github-oss` の初回リリース。
