[🇬🇧 English](../CHEATSHEET.md) | **🇫🇷 Français** | [🏠 Retour à 7 Days of Markdown](./README.md)

# Aide-mémoire Markdown

Référence synthétique en une page couvrant CommonMark, GitHub Flavored Markdown, les diagrammes Mermaid, les mathématiques LaTeX, le frontmatter YAML, les wikiliens PKM, `markdownlint`, Marp et Pandoc.

## Sommaire

- [1. Essentiel du texte](#1-essentiel-du-texte)
- [2. Listes, cases à cocher, liens et images](#2-listes-cases-à-cocher-liens-et-images)
- [3. Tableaux et GitHub Flavored Markdown](#3-tableaux-et-github-flavored-markdown)
- [4. Mermaid, maths LaTeX et HTML utile](#4-mermaid-maths-latex-et-html-utile)
- [5. Frontmatter YAML et gestion des connaissances](#5-frontmatter-yaml-et-gestion-des-connaissances)
- [6. Linting, retours sémantiques, Marp et Pandoc](#6-linting-retours-sémantiques-marp-et-pandoc)

## 1. Essentiel du texte

Leçon complète : [Jour 1 : Essentiel du texte & blocs de code](./01_Jour_Essentiel_Du_Texte/README.md)

### Titres et piège Setext

```markdown
# H1 Titre principal du document
## H2 Section majeure
### H3 Sous-section
#### H4 Groupe
##### H5 Sous-titre mineur
###### H6 Niveau le plus fin
```

CommonMark impose une espace entre `#` et le texte du titre. Gardez un seul titre H1 par fichier pour préserver la hiérarchie accessible du document.

Attention au piège des titres Setext : écrire `---` directement sous une ligne de texte sans ligne vide transforme cette ligne en titre H2 au lieu de tracer un séparateur horizontal :

```markdown
Incorrect : affiche un titre H2
---

Correct : la ligne vide avant le séparateur produit une balise <hr>

---
```

Vous pouvez aussi écrire `***` ou `___` sur une ligne isolée pour éviter toute collision avec les titres Setext ou le frontmatter YAML.

### Mise en forme en ligne et échappement

| Usage | Syntaxe | Rendu |
| :--- | :--- | :--- |
| Gras | `**texte important**` | **texte important** |
| Italique | `*texte accentué*` | *texte accentué* |
| Gras et italique | `***les deux***` | ***les deux*** |
| Barré (GFM) | `~~obsolète~~` | ~~obsolète~~ |
| Code en ligne | `` `git status` `` | `git status` |
| Accent grave dans du code en ligne | ``` `` `echo ok` `` ``` | `` `echo ok` `` |
| Ponctuation échappée | `\*pas en italique\*` | \*pas en italique\* |

Échappez les caractères Markdown littéraux avec une barre oblique inversée (`\`) : `\\`, `` \` ``, `\*`, `\_`, `\{`, `\}`, `\[`, `\]`, `\(`, `\)`, `\#`, `\+`, `\-`, `\.`, `\!`, `\|`.

### Paragraphes, sauts de ligne et citations

Séparez les paragraphes par une ligne vide. Pour forcer un retour à la ligne `<br>` à l'intérieur d'un paragraphe, ajoutez `\` en fin de ligne (plus lisible dans les diffs que deux espaces finales) :

```markdown
La première ligne se termine par un antislash.\
La seconde ligne reste dans le même paragraphe.

> Citation principale.
>
> > Citation imbriquée.
```

### Blocs de code délimités

Ajoutez un identifiant de langage après les trois accents graves d'ouverture (`bash`, `python`, `json`, `yaml`, `diff`, `text`). Lorsque vous documentez du Markdown contenant déjà trois accents graves, entourez le bloc externe avec quatre accents graves (` ```` `) :

````markdown
```python
def saluer(nom: str) -> str:
    return f"Bonjour, {nom}"
```
````

## 2. Listes, cases à cocher, liens et images

Leçon complète : [Jour 2 : Listes, liens & images](./02_Jour_Listes_Liens_Et_Images/README.md)

### Listes et cases à cocher

```markdown
- Élément A
- Élément B
  - Sous-élément (indenté de 2 espaces sous `- `)
  - Deuxième sous-élément
- Élément sur plusieurs paragraphes

  Alignez le paragraphe suivant sur le début du texte parent.

1. Première étape ordonnée
1. La numérotation paresseuse s'incrémente automatiquement au rendu
   1. Sous-étape alignée sous le texte parent (3 espaces sous `1. `)

- [x] Tâche GFM terminée
- [ ] Tâche GFM à faire
```

### Liens, références et ancres de titres

| Type de lien | Syntaxe | Remarques |
| :--- | :--- | :--- |
| Lien en ligne | `[Docs](https://commonmark.org "Titre optionnel")` | Utilisez un intitulé explicite |
| Lien par référence | `[Spec][cm-spec]` avec `[cm-spec]: https://spec.commonmark.org` | Allège le texte des longues URL |
| Lien automatique | `<https://example.com>` ou `<ops@example.com>` | Les chevrons forcent un lien cliquable |
| Ancre interne | `[Section 1](#1-essentiel-du-texte)` | Minuscules, ponctuation retirée, espaces en `-` |
| Chemin relatif | `[Jour 1](./01_Jour_Essentiel_Du_Texte/README.md)` | Préférez `./` et `../` dans un dépôt |

Règle des ancres GitHub : la ponctuation (`&`, `/`, `,`, `:`) est supprimée sans fusionner les espaces voisines. Un titre comme `Tableaux & GFM` devient donc `#tableaux--gfm` avec deux tirets.

### Images et images cliquables

```markdown
![Schéma du workflow Docs-as-Code](../assets/markdown-workflow.svg "Titre optionnel")

[![Badge de statut](../assets/badge-sample.svg)](./README.md)
```

Renseignez toujours le texte alternatif (`alt`) pour l'accessibilité et le repli si l'image ne charge pas.

## 3. Tableaux et GitHub Flavored Markdown

Leçon complète : [Jour 3 : Tableaux & GitHub Flavored Markdown](./03_Jour_Tableaux_Et_GFM/README.md)

### Tableaux et alignement des colonnes

```markdown
| Aligné à gauche | Centré | Aligné à droite | Barre échappée |
| :--- | :---: | ---: | :--- |
| `api` | v2.4 | 12 ms | `a \| b` |
| `worker` | v2.4 | 185 ms | `x \| y` |
```

Échappez toujours les barres verticales littérales `|` avec `\|` dans les cellules, même à l'intérieur des blocs de code en ligne, car GFM découpe les colonnes avant d'analyser les accents graves.

### Alertes GitHub

GitHub propose cinq types d'encadrés dans les citations. Évitez d'enchaîner deux alertes sans texte intermédiaire et n'imbriquez jamais une alerte dans une autre.

```markdown
> [!NOTE]
> Contexte utile que le lecteur doit retenir même en lecture rapide.

> [!TIP]
> Conseil pratique pour gagner du temps ou éviter une erreur courante.

> [!IMPORTANT]
> Prérequis indispensable pour réussir la manipulation.

> [!WARNING]
> Comportement critique ou changement cassant demandant une vérification immédiate.

> [!CAUTION]
> Risque élevé pouvant entraîner une perte de données ou une faille.
```

### Blocs repliables (`<details>`)

Laissez impérativement une ligne vide juste après `</summary>` et une ligne vide juste avant `</details>`, sinon GitHub affiche le Markdown interne en texte brut :

````markdown
<details>
<summary>Afficher la commande de migration</summary>

```bash
./scripts/migrate.sh --dry-run
```

</details>
````

### Notes de bas de page et blocs `diff`

```markdown
CommonMark a normalisé l'analyse Markdown en 2014[^1].

[^1]: Voir la [spécification CommonMark](https://spec.commonmark.org/).
```

Utilisez le langage `diff` pour colorer les lignes ajoutées (`+`) et supprimées (`-`) :

````markdown
```diff
- timeout_ms: 500
+ timeout_ms: 1500
```
````

## 4. Mermaid, maths LaTeX et HTML utile

Leçon complète : [Jour 4 : Mermaid, maths LaTeX & HTML utile](./04_Jour_Mermaid_Maths_Et_HTML/README.md)

### Modèles rapides Mermaid

Mettez les libellés de nœuds entre guillemets `["..."]` dès qu'ils contiennent des parenthèses, des crochets, des deux-points ou des slashs, et évitez les balises HTML dans les libellés.

Organigramme (`flowchart`) :

````markdown
```mermaid
flowchart LR
    A["Client (Navigateur)"] --> B["Passerelle API"]
    B --> C{"Jeton valide ?"}
    C -->|Oui| D["Service [v2]"]
    C -->|Non| E["HTTP 401"]
```
````

Diagramme de séquence (`sequenceDiagram`) :

````markdown
```mermaid
sequenceDiagram
    participant Client
    participant Auth
    Client->>Auth: POST /oauth/token
    Auth-->>Client: 200 OK (JWT)
```
````

Diagramme d'états (`stateDiagram-v2`) :

````markdown
```mermaid
stateDiagram-v2
    [*] --> Brouillon
    Brouillon --> EnRelecture : Ouvrir une PR
    EnRelecture --> Publie : Fusionner
    EnRelecture --> Brouillon : Demander des corrections
```
````

### Mathématiques LaTeX

```markdown
Les formules en ligne utilisent un dollar simple sans espace interne : $O(n \log n)$ et $E = mc^2$.

Les blocs mathématiques placent `$$` sur des lignes dédiées :

$$
\text{Exactitude} = \frac{VP + VN}{VP + VN + FP + FN}
$$

Échappez les montants en dollars lorsque deux valeurs figurent sur la même ligne : de \$5 à \$20 par mois.
```

### Balises HTML ciblées

Réservez le HTML brut aux éléments absents de Markdown :

```html
Appuyez sur <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> pour ouvrir la palette.

L'eau s'écrit H<sub>2</sub>O et la complexité vaut O(n<sup>2</sup>).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark-logo.svg">
  <source media="(prefers-color-scheme: light)" srcset="light-logo.svg">
  <img alt="Logo du projet" src="light-logo.svg" width="240">
</picture>
```

Passez à une balise `<table>` HTML lorsqu'une cellule doit contenir plusieurs paragraphes, des listes, des blocs de code ou des attributs `colspan` et `rowspan`.

## 5. Frontmatter YAML et gestion des connaissances

Leçon complète : [Jour 5 : Frontmatter YAML, PKM & Docs-as-Code](./05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md)

### Frontmatter YAML

Le frontmatter doit débuter à la ligne 1 par `---` et se fermer par `---` (Hugo et Zola acceptent aussi `+++` pour TOML). Placez entre guillemets toute chaîne contenant `: ` ou `#` pour éviter une erreur d'analyse YAML.

```yaml
---
title: "ADR-014 : Basculer l'index de recherche vers SQLite FTS5"
date: 2026-12-03
status: accepted
tags:
  - architecture
  - recherche
draft: false
---
```

### Wikiliens PKM et callouts Obsidian

| Syntaxe | Usage | Rôle |
| :--- | :--- | :--- |
| Wikilien simple | `[[2026-12-03 Notes de version]]` | Relier des notes par nom de fichier dans Obsidian, Logseq ou Foam |
| Wikilien avec alias | `[[ADR-014\|Décision index]]` | Texte affiché personnalisé (échappez `\|` dans les tableaux) |
| Lien vers un titre | `[[Guide déploiement#Rollback]]` | Pointer vers une section précise d'une autre note |
| Inclusion | `![[Schéma architecture]]` ou `![[diagram.png\|480]]` | Intégrer une note ou redimensionner une image dans Obsidian |
| Callout repliable | `> [!tip]- Afficher la checklist` | Fermé par défaut (`-`) ou ouvert par défaut (`+`) |

Pour publier des notes sur GitHub ou via un générateur statique (MkDocs, Docusaurus, Starlight), convertissez les `[[wikiliens]]` en liens relatifs standard (`[ADR-014](./adr-014.md)`), sauf si un greffon les résout à la compilation.

## 6. Linting, retours sémantiques, Marp et Pandoc

Leçon complète : [Jour 6 : Qualité (markdownlint), slides Marp & Pandoc](./06_Jour_Qualite_Slides_Et_Publication/README.md)

### Règles `markdownlint` courantes

| Règle | Signification | Réglage conseillé en équipe |
| :--- | :--- | :--- |
| `MD013` | Longueur de ligne (80 caractères par défaut) | Désactiver (`false`) avec les retours sémantiques |
| `MD022` | Lignes vides autour des titres | Laisser actif |
| `MD024` | Titres en double | Régler `"siblings_only": true` pour les changelogs |
| `MD025` | Plusieurs titres H1 | Laisser actif (un seul H1 par fichier) |
| `MD031` | Lignes vides autour des blocs de code | Laisser actif |
| `MD032` | Lignes vides autour des listes | Laisser actif |
| `MD033` | HTML en ligne | Autoriser `details`, `summary`, `kbd`, `sub`, `sup`, `picture`, `source`, `img`, `div` |
| `MD040` | Langage requis sur les blocs de code | Laisser actif (utiliser `text` pour les sorties brutes) |
| `MD041` | Titre H1 en première ligne | Laisser actif (le frontmatter YAML est ignoré automatiquement) |

Configuration `.markdownlint.json` minimale :

```json
{
  "default": true,
  "MD013": false,
  "MD024": { "siblings_only": true },
  "MD033": {
    "allowed_elements": ["details", "summary", "kbd", "sub", "sup", "picture", "source", "img", "div", "br"]
  }
}
```

Exécutez le contrôle en local ou en CI avec `npx markdownlint-cli2 "**/*.md"`.

### Retours à la ligne sémantiques

Coupez vos phrases aux frontières logiques pour que chaque phrase ou proposition occupe sa propre ligne. Les moteurs Markdown fusionnent les retours simples en espaces à l'affichage, tandis que `git diff` isole précisément la phrase modifiée :

```markdown
Écrivez une phrase par ligne à l'intérieur d'un paragraphe.
Si une relecture corrige la deuxième phrase, seule la ligne deux change dans le diff.
Les lignes voisines restent intactes.
```

### Présentations Marp

Activez Marp dans le frontmatter YAML et séparez les diapositives par `---` :

```markdown
---
marp: true
theme: default
paginate: true
---

<!-- _class: lead -->

# Revue d'architecture
Point trimestriel Docs-as-Code

---

## Ordre du jour

- Contrôles CI sur la documentation
- Maintenance des schémas Mermaid

<!-- Note présentateur : garder cette diapo sous deux minutes. -->
```

Exportez le jeu de slides en ligne de commande : `npx @marp-team/marp-cli slides.md --pdf -o slides.pdf`.

### Commandes Pandoc courantes

```bash
# Page HTML autonome avec sommaire
pandoc manuel.md -o manuel.html --standalone --toc

# PDF via Typst (rapide, sans installation complète de TeX Live)
pandoc manuel.md -o manuel.pdf --pdf-engine=typst --toc

# Document Word DOCX pour diffusion externe
pandoc manuel.md -o manuel.docx --toc

# Livre électronique EPUB avec métadonnée de titre
pandoc manuel.md -o livre.epub --metadata title="Manuel technique"
```

[🇬🇧 English](../CHEATSHEET.md) | **🇫🇷 Français** | [🏠 Retour à 7 Days of Markdown](./README.md)
