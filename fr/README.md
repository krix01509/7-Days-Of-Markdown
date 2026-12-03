<div align="center">

![7 Days of Markdown](../assets/banner.svg)

[🇬🇧 English](../README.md) | **🇫🇷 Français**

[![Parcours : 7 jours](https://img.shields.io/badge/Parcours-7_jours-38bdf8?style=flat-square)](#programme-sur-7-jours)
[![Langues : EN / FR](https://img.shields.io/badge/Langues-EN_%2F_FR-818cf8?style=flat-square)](../README.md)
[![Spec : CommonMark + GFM](https://img.shields.io/badge/Spec-CommonMark_%2B_GFM-34d399?style=flat-square)](./CHEATSHEET.md)
[![Licence : MIT](https://img.shields.io/badge/Licence-MIT-475569?style=flat-square)](../LICENSE)
[![Markdown Mastered](../assets/badge-sample.svg)](./CHEATSHEET.md)

Sept leçons pratiques pour rédiger de la documentation technique, des bases de connaissances, des présentations et des dépôts open source en Markdown.

[Aide-mémoire rapide](./CHEATSHEET.md) · [Programme](#programme-sur-7-jours) · [Mode d'emploi](#comment-suivre-ce-cours)

</div>

## Pourquoi 7 jours (et pas 30) ?

Apprendre Python en 30 jours se justifie par les types, les boucles, la programmation objet et la bibliothèque standard. La syntaxe de CommonMark tient sur quelques pages : une après-midi suffit pour lire les règles de base, et étaler Markdown sur un mois obligerait à remplir le calendrier de répétitions.

Sept séances de 35 à 45 minutes couvrent tout l'écosystème Markdown utilisé aujourd'hui dans les dépôts logiciels. Le jour 1 regroupe toute la mise en forme du texte et les blocs de code. Les jours 2 à 4 traitent des listes, des liens, de GitHub Flavored Markdown, des diagrammes Mermaid, des formules LaTeX et des balises HTML ciblées. Les jours 5 et 6 passent aux flux de prise de notes et de publication : métadonnées YAML, bases Obsidian, générateurs Docs-as-Code, règles `markdownlint`, diapositives Marp et export Pandoc. Le jour 7 réunit ces éléments dans la documentation complète d'un dépôt open source.

## Programme sur 7 jours

| Jour | Sujet | Compétences abordées | Mini-projet | Solution |
| :--- | :--- | :--- | :--- | :--- |
| Jour 1 | [Jour 1 : Essentiel du texte & blocs de code](./01_Jour_Essentiel_Du_Texte/README.md) | Titres ATX et Setext, emphase, citations, code en ligne et blocs, échappement | Mettre en forme des notes de version CLI brutes | [Solution 01](./01_Jour_Essentiel_Du_Texte/solution_01.md) |
| Jour 2 | [Jour 2 : Listes, liens & images](./02_Jour_Listes_Liens_Et_Images/README.md) | Listes imbriquées, cases à cocher, liens de référence, ancres, images locales | Structurer des notes de projet en liste d'accueil avec ressources locales | [Solution 02](./02_Jour_Listes_Liens_Et_Images/solution_02.md) |
| Jour 3 | [Jour 3 : Tableaux & GitHub Flavored Markdown](./03_Jour_Tableaux_Et_GFM/README.md) | Alignement de tableaux, 5 alertes GFM, blocs `<details>`, notes de bas de page, `diff` | Transformer des notes de PR en annonce de version avec alertes et diff | [Solution 03](./03_Jour_Tableaux_Et_GFM/solution_03.md) |
| Jour 4 | [Jour 4 : Mermaid, maths LaTeX & HTML utile](./04_Jour_Mermaid_Maths_Et_HTML/README.md) | Diagrammes de flux, séquence et états, formules LaTeX, `<kbd>`, `<picture>`, `<table>` | Convertir des notes d'architecture et formules brutes en spécification visuelle | [Solution 04](./04_Jour_Mermaid_Maths_Et_HTML/solution_04.md) |
| Jour 5 | [Jour 5 : Frontmatter YAML, PKM & Docs-as-Code](./05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md) | Métadonnées YAML, `[[wikiliens]]` et callouts Obsidian, ADR MkDocs et Docusaurus | Réécrire des notes de réunion brutes en ADR portable avec frontmatter | [Solution 05](./05_Jour_Frontmatter_PKM_Et_DocsAsCode/solution_05.md) |
| Jour 6 | [Jour 6 : Qualité (markdownlint), slides Marp & Pandoc](./06_Jour_Qualite_Slides_Et_Publication/README.md) | Règles `markdownlint`, retours sémantiques, slides Marp, exports Pandoc PDF/DOCX | Corriger un brouillon plein d'erreurs et produire un jeu de slides Marp | [Solution 06](./06_Jour_Qualite_Slides_Et_Publication/solution_06.md) |
| Jour 7 | [Jour 7 : Capstone — Documentation Open-Source](./07_Jour_Capstone_Documentation_OpenSource/README.md) | Fichiers `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md` et checklists de publication | Construire une suite documentaire open source à partir de notes brutes | [Solution 07](./07_Jour_Capstone_Documentation_OpenSource/solution_07.md) |

## Comment suivre ce cours

![Chaîne Docs-as-Code de la source .md au linter et aux sorties](../assets/markdown-workflow.svg)

Chaque leçon place le code Markdown brut juste au-dessus de son rendu réel, suivi d'un mini-projet sur texte brut et d'un corrigé séparé.

### Option A : Lire et tester sur GitHub

Ouvrez directement le fichier `README.md` de chaque jour dans votre navigateur. GitHub affiche nativement CommonMark, les tableaux GFM, les alertes, les schémas Mermaid et les équations LaTeX, ce qui permet d'observer le résultat sans installation locale. Rédigez votre essai dans un brouillon avant d'ouvrir `solution_0X.md`.

### Option B : Cloner le dépôt en local

Clonez le projet si vous souhaitez éditer les exercices dans VS Code ou Obsidian et exécuter les outils CLI sur votre machine :

```bash
git clone https://github.com/krix01509/7-Days-Of-Markdown.git
cd 7-Days-Of-Markdown
```

Copiez le texte brut du mini-projet dans un nouveau fichier `.md`, ouvrez l'aperçu côte à côte dans VS Code (`Ctrl+Shift+V` sous Linux/Windows ou `Cmd+Shift+V` sous macOS), puis comparez votre rendu avec le fichier `solution_0X.md` correspondant.

## Outils locaux optionnels

Les jours 1 à 4 demandent uniquement un navigateur ou un éditeur de texte. Les séances suivantes s'appuient sur des outils gratuits que vous pouvez installer au besoin :

- VS Code (aperçu Markdown intégré, extensions Mermaid et `markdownlint`)
- Obsidian (optionnel pour les exercices `[[wikiliens]]` et graphe PKM du jour 5)
- Node.js avec `markdownlint-cli2` et `@marp-team/marp-cli` (lint et export de slides au jour 6)
- Pandoc (conversion vers HTML, PDF, DOCX et EPUB au jour 6)

## Structure du dépôt

```text
7-Days-Of-Markdown/
├── README.md                                        # Accueil anglais
├── CHEATSHEET.md                                    # Aide-mémoire anglais
├── LICENSE                                          # Licence MIT
├── assets/                                          # Schémas SVG et badges partagés
├── 01_Day_Text_Essentials/                          # Leçons anglaises + solutions
├── ...
└── fr/                                              # Édition française complète
    ├── README.md                                    # Accueil français
    ├── CHEATSHEET.md                                # Aide-mémoire français
    ├── 01_Jour_Essentiel_Du_Texte/                  # Jour 1 + solution_01.md
    └── ...
```

## Aide-mémoire et licence

Gardez [fr/CHEATSHEET.md](./CHEATSHEET.md) sous la main pour retrouver en une page la syntaxe des jours 1 à 6 (version anglaise : [CHEATSHEET.md](../CHEATSHEET.md)).

Ce cours est publié sous [licence MIT](../LICENSE).
