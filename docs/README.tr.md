# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Ajan skilli: yıldız sayılarına güvenmeden GitHub'taki açık kaynak depoları (kütüphaneler, CLI araçları, MCP sunucuları ve mimari referansları) kod düzeyinde arayan, doğrulayan ve karşılaştıran.**

[🇬🇧 English](../README.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | [🇫🇷 Français](README.fr.md) | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | **[🇹🇷 Türkçe](README.tr.md)** | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Ne yapar

- ⚡ **TL;DR ve Decision Framework:** hızlı 5 adımlı akış + kullanıcı görevlerini arama kanallarına ve GitHub niteleyicilerine eşleyen net bir matris.
- 🎯 **Proje bağlamı ve kenar durumları:** önce manifesto dosyalarını denetler; adlandırılmış depolar (sadece doğrulama), gizliliğe duyarlı projeler ve ağır bağımlılıkları ele alır.
- 🔍 **Özenle seçilmiş awesome-listesi ve dinamik arama:** 10 temel kataloğa doğrudan bağlantı + `awesome-<domain>` araması.
- 🧪 **Kod düzeyinde doğrulama:** manifestolar, test/CI, bus faktörü, kilitlenme ve gizli tuzakları (telemetri, `postinstall` betikleri) denetler.
- 🛑 **Standart çıktı ve HARD STOP:** deterministik bir karşılaştırma tablosu (**MVP pick**, **Fallback**, **Defer** + isteğe bağlı runner-uplar "Also worth considering") üretir; açık onay olmadan kurulumları, doğrulama çalıştırmalarını ve `--dry-run` taramalarını engeller.
- 📋 **Tek depo kararı:** "Bu depo güvenli mi?" istekleri için adanmış şablon (License / Activity / Bus factor / CI / Risks / Production-safe?).
- 🚀 **Daha açık tetikleyiciler:** açıklama, tetiklenme eksikliğini azaltmak için açık tetikleyici cümleler içerir.

## 📖 Nasıl kullanılır

Skill'i kurun, ardından ajanımdan açık kaynak çözümler bulmasını veya karşılaştırmalarını isteyin:

```
"Python için dağıtık görev kuyrukları için en iyi OSS'i bul"
"Bu GitHub deposu üretim için güvenli mi? <URL>"
"Celery vs RQ vs Dramatiq karşılaştır — MVP pick / Fallback / Defer"
"SaaS panelimize en iyi self-hosted alternatif hangisi?"
```

Ajan:
1. Çakışmaları önlemek için proje manifestolarınızı denetler.
2. Özenle seçilen awesome-listeler + GitHub'ta arar.
3. Doğrulama: bus faktörü, CI, telemetri, `postinstall` tuzakları.
4. Standartlaştırılmış bir karşılaştırma tablosu üretir.
5. **STOP** — açık onayınız olmadan kurulum yapılmaz.

## 🔍 Arama stratejisi

Skill iki kademeli bir yaklaşım kullanır:

**Kademe 1: Özenle seçilmiş kataloğlar (10 awesome-liste)**
- [Awesome meta-indeksi](https://github.com/sindresorhus/awesome) — alan bazında listeler keşfedin
- [MCP sunucuları](https://github.com/punkpeye/awesome-mcp-servers)
- [Açık API'ler](https://github.com/public-apis/public-apis)
- [Build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
- [Python](https://github.com/vinta/awesome-python)
- [Node.js / TS](https://github.com/sindresorhus/awesome-nodejs)
- [Go](https://github.com/avelino/awesome-go)
- [CLI araçları](https://github.com/agarrharr/awesome-cli-apps)
- [Self-hosted / Docker](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [Güvenlik](https://github.com/sbilly/awesome-security)

**Kademe 2: Hedefli GitHub araması**
- Kütüphaneler: `<task> language:<lang> stars:>100`
- MCP sunucuları: `<tool> topic:mcp-server`
- Mimari referanslar: `<domain> stars:>200`
- Niş alanlar: `awesome-<domain>` — GitHub **depo adının bir deseni**dir (bir CLI komutu değildir); ör. `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories. Ya da `topic:awesome <domain>`

## 🛡️ Doğrulama ölçütleri

Ajan adayları şu durumlarda **reddeder**:
- ❌ Arşivlenmiş / bakımsız depolar
- ❌ CI yok, test yok veya CI başarısız
- ❌ Bus faktörü = 1 (tek pasif yazar)
- ❌ Zorunlu bulut telemetrisi veya kimlik doğrulama
- ❌ Şüpheli `postinstall` / derleme betikleri
- ❌ Lisans çakışması (ör. MIT projede GPL)
- ❌ Donanımınıza sığmayan ağır bağımlılıklar

Ajan şunları **denetler**:
- ✅ `LICENSE`, `README.md`, `package.json` / `pyproject.toml` / `Cargo.toml`
- ✅ `.github/workflows` (CI durumu, test kapsamı)
- ✅ `CODEOWNERS` (bus faktörü)
- ✅ Son 30 günün commit'leri (aktivite)
- ✅ Açık sorunlar (kritik hatalar, özellik istekleri)

**Aktivite penceresi (90 gün):** <30 gün = aktif · 30–90 gün = şüpheli (seçmeden önce doğrulayın) · 6+ ay = **Defer** (reddetme değil)

## 📊 Çıktı biçimi

Ajan standartlaştırılmış bir karşılaştırma tablosu üretir:

| # | Aday | Lisans | Yığın | Aktivite / CI | Riskler / Gizlilik | Karar |
|---|---|---|---|---|---|---|
| 1 | [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | Son commit: 2 gün önce, CI yeşil | Sadece yerel, telemetrisiz | **MVP pick** |
| 2 | [owner/repo](https://github.com/owner/repo) | Apache-2.0 | Node 18+ | Son commit: 1 hafta önce, 3 açık kritik sorun | Bulut telemetrisi | Fallback |
| 3 | [owner/repo](https://github.com/owner/repo) | GPL | Go 1.21 | Son commit: 6 ay önce, pasif | Lisans çakışması | **Defer** |
| — | [owner/repo](https://github.com/owner/repo) | [lisans] | [yığın] | [aktivite] | [riskler] | Also worth considering |

**Öneri:** "[Koşul] ise #1'i kur, yoksa [koşul] ise #2'yi kur"

"Bu tek depo güvenli mi?" istekleri için ajan **tek depo kararı** şablonunu kullanır:

| Sinyal | Bulgu |
|---|---|
| License | [SPDX + 1 satır not] |
| Activity | [son commit, sürüm sıklığı] |
| Bus factor | [90 gün içinde n katkıcı] |
| CI / testler | [workflows, kapsam] |
| Temel riskler | [telemetri, postinstall, kilitlenme] |
| Production-safe? | **Evet / Hayır / Defer** + 1 satır gerekçe |

**HARD STOP:** Kullanıcıdan açık onay almadan kurulum, doğrulama çalıştırması veya `--dry-run` taraması yapılmaz.

> **Not:** Ajan istemciniz otomatik onay (auto-approve) modunda çalışıyorsa, HARD STOP yalnızca bilgilendirme niteliğindedir — yürürlüklük istemcinin araç izin katmanına (ask/deny) aittir.

## ❓ SSS

**S: Hiçbir OSS gereksinimlerimi karşılamıyorsa ne olur?**
C: Ajan, adayların neden reddedildiğini açıklar; ya minimal bir özel uygulama ya da doğrulanmış non-OSS/API bir alternatifi önerir.

**S: Karşılaştırmayı atlayıp en iyi adayı hemen kurabilir miyim?**
C: Hayır. Ajan HARD STOP'u uygular — her komut çalışmadan önce açık onay gerekir.

**S: Skill çevrimdışı çalışır mı?**
C: Hayır. GitHub ve seçili kataloğlara ağ erişimi gerekir.

**S: Awesome-liste katalogunu özelleştirebilir miyim?**
C: Evet. Kataloğ URL'lerini veya arama niteleyicilerini eklemek/çıkarmak için `skills/find-github-oss/SKILL.md` dosyasını düzenleyin.

## 🚀 Kurulum

Projede yerel kurulum (önerilen):

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 🤝 Katılım

- Hataları / özellik isteklerini [GitHub Issues](https://github.com/retvil/find-github-oss/issues) üzerinden bildirin
- Çevirileri `docs/README.<lang>.md` ve `docs/CHANGELOG.<lang>.md` dosyalarına katkıda bulunun
- Yeni awesome-liste kataloğu veya doğrulama ölçütü önerin

## 💖 Yazar ve destek

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto:**

- ₿ BTC: `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON: `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20): `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20): `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL): `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Lisans

MIT
