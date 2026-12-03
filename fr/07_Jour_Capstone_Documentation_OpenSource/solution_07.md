[🇬🇧 English](../../07_Day_Capstone_OpenSource_Docs/solution_07.md) | **🇫🇷 Français**

[<< Retour à la leçon Jour 7](./README.md) | [🏠 Accueil](../README.md) | [📖 Aide-mémoire](../CHEATSHEET.md)

# Solution 07 : Suite documentaire open-source LogPulse

Ce capstone assemble les trois fichiers coordonnés (`README.md`, `CHANGELOG.md` et `CONTRIBUTING.md`) pour **LogPulse**.

> [!NOTE]
> Dans la Partie 1 ci-dessous, les images utilisent `../../assets/...` et les renvois entre documents pointent vers les ancres de cette même page (`#livrable-2-changelogmd`, `#livrable-3-contributingmd`) ainsi que vers `../../LICENSE` afin de garantir zéro lien cassé dans ce dépôt. La Partie 2 conserve les chemins autonomes (`./CHANGELOG.md`, `./CONTRIBUTING.md`, `./LICENSE`) dans des blocs de code.

---

## Partie 1 : Vitrine rendue du capstone

## Livrable 1 (README.md)

![Badge de documentation LogPulse](../../assets/badge-sample.svg)

# LogPulse

Analyseur de journaux et détecteur d'anomalies CLI en Rust qui traite les flux Nginx, JSON et syslog à 1,4 Go/s.

![Chaîne Docs-as-Code et flux CLI LogPulse](../../assets/markdown-workflow.svg)

## Démarrage rapide

```bash
cargo install logpulse
brew install logpulse-cli/tap/logpulse
logpulse tail /var/log/nginx/access.log --window 60s --threshold 3.0
```

## Pipeline de détection

```mermaid
flowchart LR
  A["Fichier log ou Stdin"] --> B["Parseur SIMD ligne par ligne"]
  B --> C["Moteur Z-Score à fenêtre glissante"]
  C --> D["Tableau terminal ou alerte JSON Webhook"]
```

LogPulse évalue chaque échantillon de latence $x$ par rapport à la moyenne $\mu$ et à l'écart-type $\sigma$ de la fenêtre active :

$$z = \frac{x - \mu}{\sigma}$$

Une alerte se déclenche dès que $|z| \ge \tau$, avec un seuil par défaut $\tau = 3.0$.

## Options CLI

| Option | Défaut | Description |
| :--- | :--- | :--- |
| `--window` | `60s` | Durée de la fenêtre glissante pour la latence de référence |
| `--threshold` | `3.0` | Seuil de z-score avant déclenchement d'une alerte |
| `--format` | `table` | Mode de sortie (`table`, `json` ou `ndjson`) |
| `--webhook` | `none` | Point d'accès HTTP POST optionnel pour les alertes JSON |
| `--quiet` | `false` | Masque la bannière de démarrage et les journaux d'information |

> [!WARNING]
> N'insérez jamais de jeton Bearer dans les URL de `--webhook`. Exportez `WEBHOOK_TOKEN` dans les variables d'environnement pour garder les secrets hors de l'historique shell et de la liste des processus.

<details>
<summary>Afficher un exemple d'alerte JSON</summary>

```json
{
  "timestamp": "2026-03-18T14:22:09Z",
  "service": "checkout-api",
  "p99_ms": 842,
  "z_score": 4.31,
  "window": "60s"
}
```

</details>

## Liens du projet

- Historique des versions : [CHANGELOG.md](#livrable-2-changelogmd)
- Guide de contribution : [CONTRIBUTING.md](#livrable-3-contributingmd)
- Licence : [Licence MIT](../../LICENSE)

---

## Livrable 2 (CHANGELOG.md)

# Changelog

Toutes les modifications notables de LogPulse suivent [Semantic Versioning](https://semver.org/lang/fr/).

## [Unreleased]

### Added

- Prise en charge des flux syslog au format RFC 5424.

### Changed

- Délai d'expiration par défaut des nouvelles tentatives `--webhook` abaissé de 5 secondes à 2 secondes.

## [1.1.0] - 2026-03-15

### Added

- Ajout du mode streaming `--format ndjson`.
- Ajout de l'option `--quiet` pour masquer les bannières de démarrage et messages d'information.

### Fixed

- Correction d'un panic du calcul sur fenêtre glissante face à des lignes vides en fin de fichier.

### Security

- Masquage des en-têtes `Authorization` dans les journaux d'erreur webhook en mode débogage.

## [1.0.0] - 2026-02-01

### Added

- Version initiale incluant le parseur SIMD, les sorties tableau et JSON, ainsi que le détecteur d'anomalies par z-score.

---

## Livrable 3 (CONTRIBUTING.md)

# Contribuer à LogPulse

Merci de contribuer à l'amélioration de LogPulse.
Chaque Pull Request déclenche automatiquement les vérifications Rust et le contrôle Markdown en CI.

## Prérequis et environnement local

Installez Rust 1.80+ et Node.js 20+ avant de compiler en local.

```bash
git clone <url-de-votre-fork>
cd logpulse
cargo test --all-targets
cargo clippy -- -D warnings
npx markdownlint-cli2 "**/*.md"
```

## Gestion des branches et commits

1. Créez votre branche depuis `main` avec le format `feat/<sujet>` ou `fix/<sujet>`.
2. Limitez chaque Pull Request à un correctif ou une fonctionnalité ciblée.
3. Rédigez les paragraphes documentaires avec des retours à la ligne sémantiques (une phrase par ligne).
4. Ajoutez une entrée sous `[Unreleased]` dans `CHANGELOG.md` dès qu'une option CLI ou un format de sortie change.

## Liste de contrôle avant revue

- [ ] `cargo test --all-targets` réussit
- [ ] `cargo clippy -- -D warnings` passe sans avertissement
- [ ] `npx markdownlint-cli2 "**/*.md"` passe sans erreur
- [ ] `CHANGELOG.md` mis à jour si le comportement public change

---

## Partie 2 : Sources Markdown complets

### Source brut 1 : `README.md`

````markdown
![Badge de documentation LogPulse](./assets/badge-sample.svg)

# LogPulse

Analyseur de journaux et détecteur d'anomalies CLI en Rust qui traite les flux Nginx, JSON et syslog à 1,4 Go/s.

![Chaîne Docs-as-Code et flux CLI LogPulse](./assets/markdown-workflow.svg)

## Démarrage rapide

```bash
cargo install logpulse
brew install logpulse-cli/tap/logpulse
logpulse tail /var/log/nginx/access.log --window 60s --threshold 3.0
```

## Pipeline de détection

```mermaid
flowchart LR
  A["Fichier log ou Stdin"] --> B["Parseur SIMD ligne par ligne"]
  B --> C["Moteur Z-Score à fenêtre glissante"]
  C --> D["Tableau terminal ou alerte JSON Webhook"]
```

LogPulse évalue chaque échantillon de latence $x$ par rapport à la moyenne $\mu$ et à l'écart-type $\sigma$ de la fenêtre active :

$$z = \frac{x - \mu}{\sigma}$$

Une alerte se déclenche dès que $|z| \ge \tau$, avec un seuil par défaut $\tau = 3.0$.

## Options CLI

| Option | Défaut | Description |
| :--- | :--- | :--- |
| `--window` | `60s` | Durée de la fenêtre glissante pour la latence de référence |
| `--threshold` | `3.0` | Seuil de z-score avant déclenchement d'une alerte |
| `--format` | `table` | Mode de sortie (`table`, `json` ou `ndjson`) |
| `--webhook` | `none` | Point d'accès HTTP POST optionnel pour les alertes JSON |
| `--quiet` | `false` | Masque la bannière de démarrage et les journaux d'information |

> [!WARNING]
> N'insérez jamais de jeton Bearer dans les URL de `--webhook`. Exportez `WEBHOOK_TOKEN` dans les variables d'environnement pour garder les secrets hors de l'historique shell et de la liste des processus.

<details>
<summary>Afficher un exemple d'alerte JSON</summary>

```json
{
  "timestamp": "2026-03-18T14:22:09Z",
  "service": "checkout-api",
  "p99_ms": 842,
  "z_score": 4.31,
  "window": "60s"
}
```

</details>

## Liens du projet

- Historique des versions : [CHANGELOG.md](./CHANGELOG.md)
- Guide de contribution : [CONTRIBUTING.md](./CONTRIBUTING.md)
- Licence : [Licence MIT](./LICENSE)
````

### Source brut 2 : `CHANGELOG.md`

````markdown
# Changelog

Toutes les modifications notables de LogPulse suivent [Semantic Versioning](https://semver.org/lang/fr/).

## [Unreleased]

### Added

- Prise en charge des flux syslog au format RFC 5424.

### Changed

- Délai d'expiration par défaut des nouvelles tentatives `--webhook` abaissé de 5 secondes à 2 secondes.

## [1.1.0] - 2026-03-15

### Added

- Ajout du mode streaming `--format ndjson`.
- Ajout de l'option `--quiet` pour masquer les bannières de démarrage et messages d'information.

### Fixed

- Correction d'un panic du calcul sur fenêtre glissante face à des lignes vides en fin de fichier.

### Security

- Masquage des en-têtes `Authorization` dans les journaux d'erreur webhook en mode débogage.

## [1.0.0] - 2026-02-01

### Added

- Version initiale incluant le parseur SIMD, les sorties tableau et JSON, ainsi que le détecteur d'anomalies par z-score.

[Unreleased]: https://github.com/logpulse-cli/logpulse/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/logpulse-cli/logpulse/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/logpulse-cli/logpulse/releases/tag/v1.0.0
````

### Source brut 3 : `CONTRIBUTING.md`

````markdown
# Contribuer à LogPulse

Merci de contribuer à l'amélioration de LogPulse.
Chaque Pull Request déclenche automatiquement les vérifications Rust et le contrôle Markdown en CI.

## Prérequis et environnement local

Installez Rust 1.80+ et Node.js 20+ avant de compiler en local.

```bash
git clone <url-de-votre-fork>
cd logpulse
cargo test --all-targets
cargo clippy -- -D warnings
npx markdownlint-cli2 "**/*.md"
```

## Gestion des branches et commits

1. Créez votre branche depuis `main` avec le format `feat/<sujet>` ou `fix/<sujet>`.
2. Limitez chaque Pull Request à un correctif ou une fonctionnalité ciblée.
3. Rédigez les paragraphes documentaires avec des retours à la ligne sémantiques (une phrase par ligne).
4. Ajoutez une entrée sous `[Unreleased]` dans `CHANGELOG.md` dès qu'une option CLI ou un format de sortie change.

## Liste de contrôle avant revue

- [ ] `cargo test --all-targets` réussit
- [ ] `cargo clippy -- -D warnings` passe sans avertissement
- [ ] `npx markdownlint-cli2 "**/*.md"` passe sans erreur
- [ ] `CHANGELOG.md` mis à jour si le comportement public change
````

---

## Partie 3 : Points techniques à retenir

1. **Optimiser le haut du `README.md` pour l'évaluation en cinq secondes :** Placer le badge, la phrase de présentation et les trois commandes d'installation avant les schémas et tableaux permet au lecteur de tester la CLI sans faire défiler la page.
2. **Associer Mermaid et LaTeX dans la même source :** Garder le graphe de flux (`flowchart LR`) et l'équation de z-score (`$$...$$`) en texte brut facilite la relecture des changements d'architecture et de seuils statistiques dans les diffs Git.
3. **Isoler les sorties JSON verbeuses dans `<details>` :** Replier l'exemple d'alerte préserve la lisibilité globale du `README.md` tout en fournissant un format copiable au clic.
4. **Isoler les correctifs sensibles sous `### Security` :** Regrouper le masquage des en-têtes d'authentification (`1.1.0`) dans une rubrique dédiée accélère l'audit de sécurité lors d'une montée de version.
5. **Documenter les commandes exactes de la CI dans `CONTRIBUTING.md` :** Indiquer littéralement `cargo test`, `cargo clippy -- -D warnings` et `markdownlint-cli2` évite les allers-retours liés aux réglages locaux avant la fusion.

---

[<< Retour à la leçon Jour 7](./README.md) | [🏠 Accueil](../README.md) | [📖 Aide-mémoire](../CHEATSHEET.md)
