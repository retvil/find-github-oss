# 🔎 find-github-oss

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

**Skill pour agent IA : rechercher, vérifier dans le code et comparer des dépôts GitHub open-source (bibliothèques, outils CLI, serveurs MCP et références d'architecture) sans se fier aveuglément aux étoiles.**

[🇬🇧 English](../README.md) | [🇷🇺 Русский](README.ru.md) | [🇺🇦 Українська](README.uk.md) | [🇰🇿 Қазақша](README.kk.md) | [🇩🇪 Deutsch](README.de.md) | **[🇫🇷 Français](README.fr.md)** | [🇪🇸 Español](README.es.md) | [🇯🇵 日本語](README.ja.md) | [🇵🇱 Polski](README.pl.md) | [🇹🇷 Türkçe](README.tr.md) | [🇨🇳 中文](README.zh.md) | [🇹🇼 繁體中文](README.zh-TW.md)

## ✨ Ce qu'il fait

- ⚡ **TL;DR & Decision Framework :** workflow rapide en 5 étapes + matrice claire associant les tâches utilisateur aux canaux de recherche et aux qualificatifs GitHub.
- 🎯 **Contexte du projet & cas limites :** vérifie d'abord les manifestes ; gère les dépôts nommés (vetting-only), les projets sensibles à la confidentialité et les dépendances lourdes.
- 🔍 **Listes awesome curatées & recherche dynamique :** liens directs vers 10 catalogues clés + recherche `awesome-<domain>`.
- 🧪 **Vérification au niveau du code :** inspecte manifestes, tests/CI, bus factor, verrouillage et pièges cachés (télémétrie, scripts `postinstall`).
- 🛑 **Sortie standardisée & HARD STOP :** produit un tableau de comparaison déterministe (**MVP pick**, **Fallback**, **Defer** + runner-ups optionnels « Also worth considerin g ») et bloque les installations, les exécutions de vérification et les sondes `--dry-run` sans approbation explicite.
- 📋 **Verdict mono-dépôt** : modèle dédié (License / Activity / Bus factor / CI / Risks / Production-safe?) pour les demandes « ce dépôt est-il sûr ? ».
- 🚀 **Déclenchement plus explicite :** la description porte des phrases de déclenchement explicites pour réduire le sous-déclenchement.

## 📖 Comment l'utiliser

Installez le skill, puis demandez à votre agent de trouver ou de comparer des solutions open-source :

```
"Trouve le meilleur OSS pour des files de tâches distribuées en Python"
"Ce dépôt GitHub est-il sûr pour la production ? <URL>"
"Compare Celery vs RQ vs Dramatiq — MVP pick / Fallback / Defer"
"Quelle alternative auto-hébergée à notre dashboard SaaS devrais-je utiliser ?"
```

L'agent :
1. Vérifie les manifests de votre projet pour éviter les conflits.
2. Recherche dans les listes awesome curatées + GitHub.
3. Vérification : bus factor, CI, télémétrie, pièges `postinstall`.
4. Produit un tableau de comparaison standardisé.
5. **STOP** — aucune installation sans votre approbation explicite.

## 🔍 Stratégie de recherche

Le skill utilise une approche à deux niveaux :

**Niveau 1 : Catalogues curatés (10 listes awesome)**
- [Awesome méta-index](https://github.com/sindresorhus/awesome) — découvrir les listes par domaine
- [Serveurs MCP](https://github.com/punkpeye/awesome-mcp-servers)
- [API publiques](https://github.com/public-apis/public-apis)
- [Build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)
- [Python](https://github.com/vinta/awesome-python)
- [Node.js / TS](https://github.com/sindresorhus/awesome-nodejs)
- [Go](https://github.com/avelino/awesome-go)
- [Outils CLI](https://github.com/agarrharr/awesome-cli-apps)
- [Auto-hébergé / Docker](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [Sécurité](https://github.com/sbilly/awesome-security)

**Niveau 2 : Recherche ciblée sur GitHub**
- Bibliothèques : `<task> language:<lang> stars:>100`
- Serveurs MCP : `<tool> topic:mcp-server`
- Références d'architecture : `<domain> stars:>200`
- Domaines de niche : `awesome-<domain>` — un **motif de nom de dépôt GitHub** (pas une commande CLI) ; ex. `awesome-mcp-server` → https://github.com/search?q=awesome-mcp-server&type=repositories. Ou `topic:awesome <domain>`

## 🛡️ Critères de vérification

L'agent **rejette** les candidats présentant :
- ❌ Dépôts archivés / non maintenus
- ❌ Pas de CI, pas de tests ou CI en échec
- ❌ Bus factor = 1 (auteur unique inactif)
- ❌ Télémétrie cloud ou authentification obligatoire
- ❌ Scripts `postinstall` / de build suspects
- ❌ Conflits de licence (ex. GPL dans un projet MIT)
- ❌ Dépendances lourdes inadaptées à votre matériel

L'agent **inspecte** :
- ✅ `LICENSE`, `README.md`, `package.json` / `pyproject.toml` / `Cargo.toml`
- ✅ `.github/workflows` (état CI, couverture de tests)
- ✅ `CODEOWNERS` (bus factor)
- ✅ Commits des 30 derniers jours (activité)
- ✅ Issues ouvertes (bugs critiques, demandes de fonctionnalités)

**Fenêtre d'activité (90 jours) :** < 30 j = actif · 30–90 j = à retenir (à vérifier avant sélection) · 6+ mois = **Defer** (non rejet)

## 📊 Format de sortie

L'agent produit un tableau de comparaison standardisé :

| # | Candidat | Licence | Stack | Activité / CI | Risques / Confidentialité | Verdict |
|---|---|---|---|---|---|---|
| 1 | [owner/repo](https://github.com/owner/repo) | MIT | Python 3.11+ | Dernier commit : il y a 2 j, CI vert | Local uniquement, pas de télémétrie | **MVP pick** |
| 2 | [owner/repo](https://github.com/owner/repo) | Apache-2.0 | Node 18+ | Dernier commit : il y a 1 sem, 3 issues critiques ouvertes | Télémétrie cloud | Fallback |
| 3 | [owner/repo](https://github.com/owner/repo) | GPL | Go 1.21 | Dernier commit : il y a 6 mois, inactif | Conflit de licence | **Defer** |
| — | [owner/repo](https://github.com/owner/repo) | [licence] | [stack] | [activité] | [risques] | Also worth considering |

**Recommandation :** « Installez #1 si [condition], sinon #2 si [condition] »

Pour les tâches « est-ce que ce dépôt est sûr ? », l'agent utilise un modèle de **verdict mono-dépôt** :

| Signal | Constat |
|---|---|
| License | [SPDX + note d'une ligne] |
| Activity | [dernier commit, cadence de releases] |
| Bus factor | [n contributeurs sur les 90 j.] |
| CI / tests | [workflows, couverture] |
| Risques clés | [télémétrie, postinstall, lock-in] |
| Production-safe? | **Oui / Non / Defer** + raison d'une ligne |

**HARD STOP :** Aucune installation, exécution de vérification ni sonde `--dry-run` sans approbation explicite de l'utilisateur.

> **Note :** Si votre client agent fonctionne en mode auto-approbation, le HARD STOP n'est que consultatif — la force obligatoire incombe à la couche de permissions des outils du client (ask/deny).

## ❓ FAQ

**Q : Que faire si aucun OSS ne correspond à mes exigences ?**
R : L'agent expliquera pourquoi les candidats ont été rejetés et proposera soit une implémentation minimale sur mesure, soit une alternative non-OSS/API vérifiée.

**Q : Puis-je sauter la comparaison et installer directement le meilleur candidat ?**
R : Non. L'agent impose le HARD STOP — chaque commande doit être explicitement approuvée avant exécution.

**Q : Le skill fonctionne-t-il hors ligne ?**
R : Non. Il nécessite un accès réseau à GitHub et aux catalogues curatés.

**Q : Puis-je personnaliser le catalogue de listes awesome ?**
R : Oui. Modifiez `skills/find-github-oss/SKILL.md` pour ajouter/supprimer des URL de catalogues ou des qualificatifs de recherche.

## 🚀 Installation

En local dans votre projet (recommandé) :

```bash
npx skills add retvil/find-github-oss --skill find-github-oss
```

## 🤝 Contribution

- Signalez bugs / demandes de fonctionnalités via [GitHub Issues](https://github.com/retvil/find-github-oss/issues)
- Contribuez des traductions à `docs/README.<lang>.md` et `docs/CHANGELOG.<lang>.md`
- Suggérez de nouveaux catalogues de listes awesome ou des critères de vérification

## 💖 Auteur & soutien

**Alex "Nod33Eset" Myasoedov** · [GitHub](https://github.com/retvil) · [sdinc.dev](https://sdinc.dev)

**Crypto :**

- ₿ BTC : `bc1qunld3rsp37qf5gg69aune50y0qqkd0eugg7j97`
- 💎 TON : `UQDmvr4SKOxSION3Yky6aOgzAnCDXySPuAbG4EKJa5JUT7tC`
- 💵 USDT (TRC20) : `TBPJSSLu1mUcX54g9UyxUohYGf2fuRvbwd`
- 💵 USDT (ERC20) : `0x25CAED3776Ef5b18E03392bC5b254Bbd78E8180C`
- 💵 USDT (SOL) : `3qgN5z291CEcj2FUi2Zza5DioxKgNw72kC7P52pCcTrG`

## 📄 Licence

MIT
