# 📋 Journal des modifications

[![Release](https://img.shields.io/github/v/release/retvil/find-github-oss?sort=date)](https://github.com/retvil/find-github-oss/releases) [![License MIT](https://img.shields.io/badge/license-MIT-green)](../LICENSE) [![Skill](https://img.shields.io/badge/skill-find--github--oss-blue)](../skills/find-github-oss/SKILL.md) [![Clients](https://img.shields.io/badge/clients-Claude%20Code%20%7C%20OpenCode%20%7C%20Cline-purple)](../README.md)

[🇬🇧 English](../CHANGELOG.md) | [🇷🇺 Русский](CHANGELOG.ru.md) | [🇺🇦 Українська](CHANGELOG.uk.md) | [🇰🇿 Қазақша](CHANGELOG.kk.md) | [🇩🇪 Deutsch](CHANGELOG.de.md) | **[🇫🇷 Français](CHANGELOG.fr.md)** | [🇪🇸 Español](CHANGELOG.es.md) | [🇯🇵 日本語](CHANGELOG.ja.md) | [🇵🇱 Polski](CHANGELOG.pl.md) | [🇹🇷 Türkçe](CHANGELOG.tr.md) | [🇨🇳 中文](CHANGELOG.zh.md) | [🇹🇼 繁體中文](CHANGELOG.zh-TW.md)

## 🚀 [0.4.0] - 2026-12-09

### ✨ Ajouté & amélioré

- 📋 **Modèle de verdict mono-dépôt** — forme dédiée (License / Activity / Bus factor / CI / Risks / Production-safe?) pour les demandes « ce dépôt est-il sûr ? » ; plus besoin d'improviser une table à 3 candidats pour un seul dépôt.
- 🚀 **Déclenchement plus explicite** — la description porte désormais des phrases de déclenchement explicites (« ce dépôt est-il sûr pour la prod ? », « compare 3 options OSS pour X », « meilleure alternative auto-hébergée à un outil SaaS ») pour réduire le sous-déclenchement.
- 🧩 **Runner-ups (finalistes)** — le modèle de sortie autorise 1 à 2 lignes supplémentaires marquées « Also worth considering » (pas un Defer forcé) quand l'utilisateur veut une vision plus large que 3 candidats.
- 📖 **WHY plutôt que des plafonds** — 4 à 5 spots caps/MUST rigides reformulés en raisonnement ; le HARD STOP reste la seule porte de sécurité qui bénéficie d'une mise en avant accentuée.

## 🚀 [0.3.0] - 2026-12-09

### ✨ Ajouté & amélioré

- 🎯 **Cohérence SKILL ↔ docs :** le verdict « inactif depuis 6+ mois = Defer (non rejet) » a été unifié dans SKILL.md et les 12 README, avec une fenêtre d'activité de 90 jours.
- 🔍 **Recherche de niche clarifiée :** `awesome-<domain>` expliqué comme un motif de nom de dépôt GitHub avec un exemple de recherche concret.
- 🛡️ **Note sur l'auto-approbation :** le HARD STOP est désormais indiqué comme purement consultatif dans les clients en auto-approbation ; la force obligatoire incombe à la couche de permissions des outils du client.

## 🚀 [0.2.0] - 2026-12-09

### ✨ Ajouté & amélioré

- ⚡ Ajout de `TL;DR` et `Decision Framework`.
- 🛡️ Étape 5 renforcée en `HARD STOP`.
- 🧩 Ajout des Edge Cases et du tableau standardisé.

## [0.1.5] - 2026-12-09
- 🌍 Traduction complète du README et du CHANGELOG en 12 langues.
- 📚 Catalogue de listes awesome étendu + recherche dynamique `awesome-<domain>` (v0.1.4).
- 🧩 Vérification du manifeste de projet, évaluation bus-factor & verrouillage (v0.1.3).

## [0.1.4] - 2026-12-09
- 📚 Catalogue de listes awesome étendu + recherche dynamique `awesome-<domain>`.

## [0.1.3] - 2026-12-09
- 🧩 Vérification du manifeste de projet, évaluation bus-factor & verrouillage, ligne d'exemple dans le tableau.

## [0.1.2] - 2026-12-09
- 🔗 URL de catalogue directes, vérifications tests/CI & `postinstall`, tableau de comparaison.

## [0.1.1] - 2026-12-09
- 🎯 `When to Use This Skill`, qualificatifs de recherche, `When Nothing Fits`.

## [0.1.0] - 2026-12-09
- 🎉 Première version de `find-github-oss`.
