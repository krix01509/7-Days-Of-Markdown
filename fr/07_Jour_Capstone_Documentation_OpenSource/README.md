[🇬🇧 English](../../07_Day_Capstone_OpenSource_Docs/README.md) | **🇫🇷 Français**

[<< Jour 6](../06_Jour_Qualite_Slides_Et_Publication/README.md) | [🏠 Accueil](../README.md) | [📖 Aide-mémoire](../CHEATSHEET.md)

# Jour 7 : Capstone, documentation open-source et profil GitHub

**Durée estimée :** ~45 minutes

## Objectifs d'apprentissage

- Structurer un `README.md` de dépôt selon la règle des 5 secondes pour présenter l'objectif, l'installation et l'architecture dès le premier écran.
- Tenir un fichier `CHANGELOG.md` lisible et cohérent selon *Keep a Changelog* et le versionnement sémantique (SemVer).
- Rédiger un guide `CONTRIBUTING.md` donnant aux contributeurs les commandes exactes d'installation, de test et de revue.
- Concevoir un `README.md` de profil GitHub adaptatif au thème clair/sombre avec `<picture>`, sans surcharge de badges.

---

## 1. La règle des 5 secondes pour le `README.md`

Un développeur qui arrive sur un dépôt open-source décide en environ cinq secondes si l'outil répond à son besoin et s'installe facilement sur sa machine. Un `README.md` efficace répond immédiatement à ces questions avant de détailler la théorie :

1. Identité visuelle et badge d'état en haut de page.
2. Phrase d'accroche précisant l'outil, le langage ou l'environnement et sa fonction principale.
3. Démarrage rapide en 3 commandes (installation, exécution, vérification).
4. Schéma d'architecture ou de flux (Mermaid ou SVG local).
5. Tableau concis des options avec liens directs vers le guide de contribution et la licence.

### Markdown brut (squelette de `README.md`)

````markdown
![Badge de maîtrise du cours](../../assets/badge-sample.svg)

# MetricProbe

Outil CLI léger en Go qui sonde des points d'accès HTTP chaque seconde et exporte des histogrammes de latence Prometheus.

## Démarrage rapide

```bash
go install example.com/metricprobe/cmd/metricprobe@latest
metricprobe watch https://api.example.com/health --interval 5s
metricprobe report --format table
```

## Architecture

```mermaid
flowchart LR
  A["URL cible"] --> B["Sonde HTTP"]
  B --> C["Histogramme de latence"]
  C --> D["Prometheus / Terminal"]
```

## Options

| Option | Défaut | Description |
| --- | --- | --- |
| `--interval` | `1s` | Fréquence d'interrogation |
| `--format` | `table` | Format de sortie (`table` ou `prom`) |

Voir le [guide de contribution](#3-contributingmd) et la [Licence MIT](../../LICENSE).
````

### Rendu observé

![Badge de maîtrise du cours](../../assets/badge-sample.svg)

# MetricProbe

Outil CLI léger en Go qui sonde des points d'accès HTTP chaque seconde et exporte des histogrammes de latence Prometheus.

## Démarrage rapide

```bash
go install example.com/metricprobe/cmd/metricprobe@latest
metricprobe watch https://api.example.com/health --interval 5s
metricprobe report --format table
```

## Architecture

```mermaid
flowchart LR
  A["URL cible"] --> B["Sonde HTTP"]
  B --> C["Histogramme de latence"]
  C --> D["Prometheus / Terminal"]
```

## Options

| Option | Défaut | Description |
| --- | --- | --- |
| `--interval` | `1s` | Fréquence d'interrogation |
| `--format` | `table` | Format de sortie (`table` ou `prom`) |

Voir le [guide de contribution](#3-contributingmd) et la [Licence MIT](../../LICENSE).

---

## 2. `CHANGELOG.md` (*Keep a Changelog* et SemVer)

Un historique brut issu de `git log` noie les changements incompatibles sous les corrections mineures et mises à jour de dépendances. La convention [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) associe le versionnement sémantique (`MAJEURE.MINEURE.CORRECTIF`) à une section `[Unreleased]` en tête du fichier et à six catégories fixes : `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` et `Security` (n'affichez que les rubriques concernées pour chaque version).

### Markdown brut (`CHANGELOG.md`)

````markdown
# Changelog

Toutes les modifications notables de ce projet suivent [Semantic Versioning](https://semver.org/lang/fr/).

## [Unreleased]

### Added

- Prise en charge de `--timeout` par URL cible.

## [1.1.0] - 2026-03-10

### Added

- Export des histogrammes Prometheus sur `/metrics`.

### Fixed

- Fermeture des sockets TLS inactifs lorsque l'intervalle dépasse 60 secondes.

### Security

- Masquage des en-têtes `Authorization` dans les traces d'erreur de débogage.

## [1.0.0] - 2026-01-15

### Added

- Première version CLI avec sortie tableau et intervalle configurable.

[Unreleased]: https://github.com/org/metricprobe/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/org/metricprobe/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/org/metricprobe/releases/tag/v1.0.0
````

### Rendu observé

*(Dans un dépôt actif, `[Unreleased]` et les numéros de version deviennent cliquables grâce aux liens de comparaison Git déclarés en bas du fichier.)*

# Changelog

Toutes les modifications notables de ce projet suivent [Semantic Versioning](https://semver.org/lang/fr/).

## [Unreleased]

### Added

- Prise en charge de `--timeout` par URL cible.

## [1.1.0] - 2026-03-10

### Added

- Export des histogrammes Prometheus sur `/metrics`.

### Fixed

- Fermeture des sockets TLS inactifs lorsque l'intervalle dépasse 60 secondes.

### Security

- Masquage des en-têtes `Authorization` dans les traces d'erreur de débogage.

## [1.0.0] - 2026-01-15

### Added

- Première version CLI avec sortie tableau et intervalle configurable.

---

## 3. `CONTRIBUTING.md`

Un bon fichier `CONTRIBUTING.md` fournit sans détour les prérequis, les commandes de test locales, les règles de lint et le nommage des branches. Gardez le texte assez court pour qu'un contributeur le lise en entier avant d'ouvrir son terminal.

### Markdown brut (`CONTRIBUTING.md`)

````markdown
# Contribuer au projet

## Environnement local

Requiert Go 1.23+ et Node 20+ pour la vérification Markdown.

```bash
git clone <url-de-votre-fork>
cd metricprobe
go test ./...
npx markdownlint-cli2 "**/*.md"
```

## Flux de Pull Request

1. Créez une branche nommée `feat/<sujet-court>` ou `fix/<sujet-court>`.
2. Limitez chaque commit à un changement logique unique.
3. Mettez à jour `CHANGELOG.md` sous `[Unreleased]` lors de toute modification d'option publique.
4. Vérifiez que les tests et `markdownlint` réussissent avant de demander une revue.
````

### Rendu observé

# Contribuer au projet

## Environnement local

Requiert Go 1.23+ et Node 20+ pour la vérification Markdown.

```bash
git clone <url-de-votre-fork>
cd metricprobe
go test ./...
npx markdownlint-cli2 "**/*.md"
```

## Flux de Pull Request

1. Créez une branche nommée `feat/<sujet-court>` ou `fix/<sujet-court>`.
2. Limitez chaque commit à un changement logique unique.
3. Mettez à jour `CHANGELOG.md` sous `[Unreleased]` lors de toute modification d'option publique.
4. Vérifiez que les tests et `markdownlint` réussissent avant de demander une revue.

---

## 4. README de profil GitHub (`username/username/README.md`)

Un dépôt public portant exactement votre identifiant GitHub affiche son `README.md` directement sur votre page de profil au-dessus des dépôts épinglés. La balise HTML `<picture>` sélectionne une bannière SVG adaptée au thème clair ou sombre du lecteur, tandis qu'un tableau sobre remplace les murs de badges.

### Markdown brut (`username/README.md`)

````markdown
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/banner.svg">
  <source media="(prefers-color-scheme: light)" srcset="../../assets/markdown-workflow.svg">
  <img alt="Bannière graphique de présentation du profil et des flux Docs-as-Code" src="../../assets/banner.svg">
</picture>

Ingénieur systèmes spécialisé dans les outils CLI d'observabilité et les chaînes documentaires Git.

## Projets mis en avant

| Projet | Objectif | Technologies |
| --- | --- | --- |
| `metricprobe` | Sonde de latence pour points d'accès HTTP | Go, Prometheus |
| `doclint-action` | Contrôle CI des liens et de l'accessibilité Markdown | TypeScript, remark |
````

### Rendu observé

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/banner.svg">
  <source media="(prefers-color-scheme: light)" srcset="../../assets/markdown-workflow.svg">
  <img alt="Bannière graphique de présentation du profil et des flux Docs-as-Code" src="../../assets/banner.svg">
</picture>

Ingénieur systèmes spécialisé dans les outils CLI d'observabilité et les chaînes documentaires Git.

## Projets mis en avant

| Projet | Objectif | Technologies |
| --- | --- | --- |
| `metricprobe` | Sonde de latence pour points d'accès HTTP | Go, Prometheus |
| `doclint-action` | Contrôle CI des liens et de l'accessibilité Markdown | TypeScript, remark |

---

## 5. Mini-Projet 7 (Capstone final) : Suite documentaire open-source pour `LogPulse`

Produisez la documentation complète en trois fichiers (`README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`) pour **`LogPulse`** à partir des notes brutes ci-dessous.

### Texte brut de départ

````text
Projet : LogPulse (`logpulse`)
Accroche : Analyseur de journaux et détecteur d'anomalies CLI en Rust qui traite les flux Nginx, JSON et syslog à 1,4 Go/s.
Licence : MIT
Ressources locales disponibles : badge-sample.svg, markdown-workflow.svg

Installation et démarrage rapide :
- cargo install logpulse
- brew install logpulse-cli/tap/logpulse
- logpulse tail /var/log/nginx/access.log --window 60s --threshold 3.0

Architecture du pipeline :
Fichier log ou Stdin -> Parseur SIMD ligne par ligne -> Moteur Z-Score à fenêtre glissante -> Tableau terminal ou alerte JSON Webhook

Formule mathématique de détection :
z = (x - mu) / sigma
Une alerte se déclenche lorsque |z| >= tau (valeur par défaut tau = 3.0).

Options CLI :
--window | défaut : 60s | durée de la fenêtre glissante pour la latence de référence
--threshold | défaut : 3.0 | seuil de z-score avant déclenchement d'une alerte
--format | défaut : table | format de sortie : table, json ou ndjson
--webhook | défaut : none | point d'accès HTTP POST optionnel pour les alertes JSON
--quiet | défaut : false | masque la bannière de démarrage et les journaux d'information

Exemple d'alerte JSON (à placer dans un bloc pliable <details>) :
{"timestamp":"2026-03-18T14:22:09Z","service":"checkout-api","p99_ms":842,"z_score":4.31,"window":"60s"}

Consigne de sécurité importante :
Ne passez pas de jeton Bearer directement dans les URL de --webhook ; exportez WEBHOOK_TOKEN via variable d'environnement pour éviter d'exposer le secret dans l'historique shell et la liste des processus.

Notes d'historique Git et versions :
- Unreleased : Ajout du support syslog RFC 5424 ; délai par défaut des tentatives webhook abaissé de 5s à 2s.
- v1.1.0 (2026-03-15) : Ajout du mode streaming --format ndjson et de l'option --quiet ; correction d'un panic de fenêtre glissante sur les lignes vides ; sécurité : masquage des en-têtes Authorization dans les logs d'erreur de débogage.
- v1.0.0 (2026-02-01) : Version initiale avec parseur SIMD, sorties table/json et détecteur par z-score.

Notes pour les contributeurs :
- Nécessite Rust 1.80+ et Node 20+ (pour markdownlint-cli2).
- Cloner le fork, exécuter `cargo test --all-targets`, `cargo clippy -- -D warnings` et `npx markdownlint-cli2 "**/*.md"`.
- Nommage des branches : `feat/<sujet>` ou `fix/<sujet>`.
- Appliquer les retours à la ligne sémantiques dans tous les fichiers .md et mettre à jour CHANGELOG.md [Unreleased] pour tout changement d'option CLI.
````

### Liste des exigences

1. **`README.md` :** Respectez la règle des 5 secondes avec `badge-sample.svg`, une phrase de présentation, le démarrage rapide en 3 commandes, un diagramme Mermaid `flowchart LR`, la formule LaTeX du z-score (`$$...$$` et `$|z| \ge \tau$`), un tableau aligné des options CLI, une alerte GFM `[!WARNING]` sur `WEBHOOK_TOKEN`, un bloc `<details>` correctement espacé pour l'exemple JSON, et des liens vers `CHANGELOG.md`, `CONTRIBUTING.md` et la licence MIT.
2. **`CHANGELOG.md` :** Structurez `[Unreleased]`, `[1.1.0] - 2026-03-15` et `[1.0.0] - 2026-02-01` selon *Keep a Changelog* (`Added`, `Changed`, `Fixed`, `Security`).
3. **`CONTRIBUTING.md` :** Fournissez les commandes exactes (`cargo test`, `cargo clippy`, `markdownlint-cli2`), le format des branches et une liste de contrôle PR en appliquant les retours à la ligne sémantiques.

Consultez la suite documentaire complète dans [./solution_07.md](./solution_07.md).

---

[<< Jour 6](../06_Jour_Qualite_Slides_Et_Publication/README.md) | [🏠 Accueil](../README.md) | [📖 Aide-mémoire](../CHEATSHEET.md)
