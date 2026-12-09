# 🔍 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Agent Skill](https://img.shields.io/badge/agent--skill-SKILL.md-blue)](../skills/find-github-oss/SKILL.md)

**Yapay zeka ajanları için GitHub açık kaynak keşif ve gerçek kod düzeyinde filtreleme becerisi.**

[🇬🇧 English](../README.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Neden kullanmalı?

- 🧹 **Gürültüyü eler:** arşivlenmiş, boş sarmalayıcı veya terk edilmiş repoları reddeder.
- 🔬 **Gerçek kodu inceler:** `pyproject.toml`, `package.json`, `Dockerfile` ve son commitleri kontrol eder.
- ⚖️ **Net karşılaştırma:** en fazla 3 seçenek (**MVP seçimi**, **yedek**, **ertelenecek**).
- 🛡️ **Varsayılan güvenli:** açık onay olmadan hiçbir şey kurmaz.

## 📦 Yerel Kurulum (`-g` olmadan)

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## ⚙️ Nasıl Çalışır

1. 🎯 **Constraints** (`stack`, `OS`, `MIT/Apache-2.0` vs `GPL`, local vs cloud)
2. 🔎 **Targeted search** (`awesome-mcp-servers`, `public-apis`, `build-your-own-x`, GitHub)
3. 🧪 **Strict filtering** (`pyproject.toml`, `package.json`, `Dockerfile`, commits)
4. 📊 **Compare up to 3 candidates** (MVP pick, fallback, defer)
5. 🛑 **STOP** — wait for explicit user approval

## 💖 Yazar ve Destek

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Lisans

MIT
