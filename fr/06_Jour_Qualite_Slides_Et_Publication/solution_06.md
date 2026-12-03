[🇬🇧 English](../../06_Day_Linting_Slides_And_Publishing/solution_06.md) | **🇫🇷 Français**

[<< Retour à la leçon Jour 6](./README.md) | [🏠 Accueil](../README.md) | [Jour 7 >>](../07_Jour_Capstone_Documentation_OpenSource/README.md)

# Solution 06 : Audit corrigé, jeu de diapositives Marp et modèle de PR

## Diagnostic Partie A : les 10 erreurs relevées

| # | Règle ou anomalie | Défaut dans le texte brut | Correction appliquée |
| --- | --- | --- | --- |
| 1 | `MD001` (incrément de titre) | `# Guide Proxy Edge` saute directement à `#### Routage des requêtes` | Passage de `####` à `##` |
| 2 | Piège de titre Setext | `Vérifiez le TLS amont...` collé au-dessus de `---` devient un titre H2 | Ajout d'une ligne vide avant `---` |
| 3 | `MD022` (lignes autour des titres) | `## Configuration...` touche le paragraphe suivant sans ligne vide | Ajout de lignes vides avant et après chaque titre |
| 4 | `MD031` (lignes autour des blocs) | `Exécutez le contrôle de santé :` touche le ` ``` ` ouvrant et le texte touche le fermant | Ajout de lignes vides autour de chaque bloc |
| 5 | `MD040` (langage du bloc de code) | Le bloc ` ``` ` contenant `curl` n'indique aucun langage | Ajout du mot-clé `bash` (` ```bash `) |
| 6 | `MD009` (espaces de fin de ligne) | Deux espaces après `Validez les jetons  ` imposent un `<br>` en milieu de phrase | Suppression des espaces finaux et réunion de la phrase |
| 7 | Espacement `<details>` cassé | `</summary>` touche directement ` ```json ` sans ligne vide | Ajout d'une ligne vide après `</summary>` et avant `</details>` |
| 8 | Collision mathématique `$` | `$12/mois ... $48/mois` déclenche un bloc LaTeX inline sur GitHub | Échappement des deux symboles (`\$12` et `\$48`) |
| 9 | Intitulé de lien opaque | `[cliquez ici](...)` prive les lecteurs d'écran du contexte de destination | Remplacé par un lien descriptif (`règles du frontmatter YAML`) |
| 10 | `MD045` (attribut `alt` manquant) | `![](../../assets/markdown-workflow.svg)` n'a aucun texte alternatif | Ajout d'une description complète du diagramme |

---

## Partie 1 : Livrables rendus

### Livrable A : Guide Proxy Edge corrigé

# Guide Proxy Edge

## Routage des requêtes

Vérifiez le TLS amont avant d'ouvrir le trafic externe.

---

## Configuration de l'environnement

Définissez le port d'écoute dans `config.json`.
Validez les jetons avant de recharger les workers.

Exécutez le contrôle de santé :

```bash
curl -s http://localhost:8080/healthz
```

Inspectez ensuite la réponse JSON ci-dessous.

<details>
<summary>Exemple de réponse JSON</summary>

```json
{ "status": "ok", "uptime_sec": 412 }
```

</details>

Les offres commencent à \$12/mois et plafonnent à \$48/mois en facturation entreprise.
Consultez [les règles du frontmatter YAML](../05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md#1-le-frontmatter-yaml) pour le placement des métadonnées.

![Chaîne Docs-as-Code allant d'un fichier .md source au parseur et linter vers le web, les slides et le PDF](../../assets/markdown-workflow.svg)

### Livrable B1 : Aperçu de la présentation Marp en 5 diapositives

> **Diapositive 1 (`_class: lead`, `_paginate: false`) :**
>
> # Plan de déploiement Docs-as-Code
>
> Qualité Markdown unifiée et publication multi-formats
>
> *(Note orateur : Expliquer pourquoi la documentation dérive lorsqu'elle vit hors des dépôts de code.)*

> **Diapositive 2 :**
>
> ## Pourquoi les wikis dérivent
>
> - Des pages non lintées cassent selon les parseurs
> - Les paragraphes coupés à 80 colonnes brouillent les diffs de PR
> - L'absence d'attribut `alt` bloque les audits d'accessibilité

> **Diapositive 3 :**
>
> ## Garde-fou automatisé
>
> - Vérifier `.markdownlint.json` à chaque Pull Request
> - Écrire une phrase par ligne via les retours à la ligne sémantiques
> - Unifier les encarts avec les alertes GFM (`> [!NOTE]`, `> [!WARNING]`)
>
> *(Note orateur : Parcourir brièvement les options retenues dans `.markdownlint.json`.)*

> **Diapositive 4 :**
>
> ## Chaîne de publication multi-cibles
>
> - La source unique reste en fichiers `.md` simples
> - GitHub affiche nativement la documentation et les alertes GFM
> - Marp génère les diapositives et Pandoc exporte les manuels PDF et HTML

> **Diapositive 5 :**
>
> ## Liste de contrôle T2
>
> - Ajouter `.markdownlint.json` à la racine du dépôt
> - Déployer `.github/PULL_REQUEST_TEMPLATE.md`
> - Migrer les 5 principaux runbooks d'exploitation sous Git
>
> *(Note orateur : Demander à chaque responsable de service de choisir un runbook pour ce sprint.)*

### Livrable B2 : Rendu de `PULL_REQUEST_TEMPLATE.md`

## Résumé

Décrivez les changements apportés par cette Pull Request et leur justification.

## Type de changement

- [ ] Mise à jour documentaire
- [ ] Correctif
- [ ] Nouvelle fonctionnalité

## Liste de contrôle

- [ ] `markdownlint` passe en local sans erreur
- [ ] Les liens relatifs et ancres de titre fonctionnent
- [ ] Les nouvelles images et schémas ont un attribut `alt` descriptif

## Issue liée

Ferme #

---

## Partie 2 : Sources Markdown complets

### Source brut A : Guide Proxy Edge corrigé

````markdown
# Guide Proxy Edge

## Routage des requêtes

Vérifiez le TLS amont avant d'ouvrir le trafic externe.

---

## Configuration de l'environnement

Définissez le port d'écoute dans `config.json`.
Validez les jetons avant de recharger les workers.

Exécutez le contrôle de santé :

```bash
curl -s http://localhost:8080/healthz
```

Inspectez ensuite la réponse JSON ci-dessous.

<details>
<summary>Exemple de réponse JSON</summary>

```json
{ "status": "ok", "uptime_sec": 412 }
```

</details>

Les offres commencent à \$12/mois et plafonnent à \$48/mois en facturation entreprise.
Consultez [les règles du frontmatter YAML](../05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md#1-le-frontmatter-yaml) pour le placement des métadonnées.

![Chaîne Docs-as-Code allant d'un fichier .md source au parseur et linter vers le web, les slides et le PDF](../../assets/markdown-workflow.svg)
````

### Source brut B1 : Deck Marp 5 diapositives (`plan-deploiement.md`)

````markdown
---
marp: true
theme: default
paginate: true
footer: "Ingénierie Docs • T2 2026"
---

<!-- _class: lead -->
<!-- _paginate: false -->

# Plan de déploiement Docs-as-Code

Qualité Markdown unifiée et publication multi-formats

<!-- Note orateur : Expliquer pourquoi la documentation dérive lorsqu'elle vit hors des dépôts de code. -->

---

## Pourquoi les wikis dérivent

- Des pages non lintées cassent selon les parseurs
- Les paragraphes coupés à 80 colonnes brouillent les diffs de PR
- L'absence d'attribut `alt` bloque les audits d'accessibilité

---

## Garde-fou automatisé

- Vérifier `.markdownlint.json` à chaque Pull Request
- Écrire une phrase par ligne via les retours à la ligne sémantiques
- Unifier les encarts avec les alertes GFM (`> [!NOTE]`, `> [!WARNING]`)

<!-- Note orateur : Parcourir brièvement les options retenues dans `.markdownlint.json`. -->

---

## Chaîne de publication multi-cibles

- La source unique reste en fichiers `.md` simples
- GitHub affiche nativement la documentation et les alertes GFM
- Marp génère les diapositives et Pandoc exporte les manuels PDF et HTML

---

## Liste de contrôle T2

- Ajouter `.markdownlint.json` à la racine du dépôt
- Déployer `.github/PULL_REQUEST_TEMPLATE.md`
- Migrer les 5 principaux runbooks d'exploitation sous Git

<!-- Note orateur : Demander à chaque responsable de service de choisir un runbook pour ce sprint. -->
````

### Source brut B2 : `.github/PULL_REQUEST_TEMPLATE.md`

````markdown
## Résumé

Décrivez les changements apportés par cette Pull Request et leur justification.

## Type de changement

- [ ] Mise à jour documentaire
- [ ] Correctif
- [ ] Nouvelle fonctionnalité

## Liste de contrôle

- [ ] `markdownlint` passe en local sans erreur
- [ ] Les liens relatifs et ancres de titre fonctionnent
- [ ] Les nouvelles images et schémas ont un attribut `alt` descriptif

## Issue liée

Ferme #
````

---

## Partie 3 : Points techniques à retenir

1. **Séparer les lignes Setext des filets horizontaux :** Laissez systématiquement une ligne vide au-dessus de `---`, ou imposez `"MD003": { "style": "atx" }` dans `markdownlint` pour interdire la syntaxe Setext.
2. **Échapper les paires de `$` monétaires :** Sur GitHub, deux signes `$` sur une même ligne déclenchent une formule LaTeX inline ; l'antislash (`\$`) désamorce l'interpréteur mathématique.
3. **Pourquoi `<details>` exige des lignes vides internes :** CommonMark suspend l'analyse des blocs Markdown à l'intérieur des balises HTML tant qu'une ligne vide ne sépare pas `</summary>` du bloc de code ou de la liste qui suit.
4. **Portée locale des directives Marp :** Préfixer une directive par un tiret bas (`_class: lead`, `_paginate: false`) limite son effet à la diapositive courante sans modifier le thème du reste de la présentation.

---

[<< Retour à la leçon Jour 6](./README.md) | [🏠 Accueil](../README.md) | [Jour 7 >>](../07_Jour_Capstone_Documentation_OpenSource/README.md)
