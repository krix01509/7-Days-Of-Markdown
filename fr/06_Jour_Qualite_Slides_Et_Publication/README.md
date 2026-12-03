[🇬🇧 English](../../06_Day_Linting_Slides_And_Publishing/README.md) | **🇫🇷 Français**

[<< Jour 5](../05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md) | [🏠 Accueil](../README.md) | [Jour 7 >>](../07_Jour_Capstone_Documentation_OpenSource/README.md)

# Jour 6 : Qualité (`markdownlint`), accessibilité, diapositives et publication

**Durée estimée :** ~45 minutes

## Objectifs d'apprentissage

- Prévenir les divergences d'analyse et garder des `git diff` lisibles grâce à `markdownlint` et aux retours à la ligne sémantiques.
- Rédiger des documents accessibles avec des intitulés de liens explicites, des attributs `alt` renseignés et des en-têtes de tableaux complets.
- Produire des présentations avec Marp, exporter en PDF/DOCX/EPUB/HTML avec Pandoc et normaliser les modèles de PR et d'issues sur GitHub.

---

## 1. Contrôle qualité (`markdownlint`) et diffs Git lisibles

CommonMark tolère plusieurs variantes pour les titres, les listes et les blocs de code, si bien que GitHub, Pandoc et MkDocs produisent parfois un HTML différent lorsque l'espacement est négligé. Ajouter `markdownlint` dans la CI bloque ces anomalies avant la fusion.

### Hiérarchie des titres (`MD001`) et lignes vides (`MD022`, `MD031`)

Sauter un niveau de titre casse l'arborescence lue par les lecteurs d'écran et les générateurs de table des matières. Omettre les lignes vides autour des titres ou des blocs de code provoque des erreurs de rendu dans CommonMark strict et Pandoc.

**Markdown brut (cassé puis corrigé) :**

````markdown
<!-- Cassé : saute H2, omet les lignes vides autour du titre et du bloc -->
# Service Worker
#### Options de démarrage
Définissez les variables d'environnement :
```bash
export LOG_LEVEL=info
```
Vérifiez l'état du service après le lancement.

<!-- Corrigé : enchaînement H1 -> H2 et lignes vides autour des titres et blocs -->
# Service Worker

## Options de démarrage

Définissez les variables d'environnement :

```bash
export LOG_LEVEL=info
```

Vérifiez l'état du service après le lancement.
````

**Rendu observé (version corrigée) :**

# Service Worker

## Options de démarrage

Définissez les variables d'environnement :

```bash
export LOG_LEVEL=info
```

Vérifiez l'état du service après le lancement.

### Espaces de fin de ligne (`MD009`) et langages de code (`MD040`)

Deux espaces invisibles en fin de ligne déclenchent un saut forcé `<br>` en CommonMark. Un bloc de code sans identifiant de langage désactive la coloration syntaxique et prive les outils d'assistance d'information sur le contenu.

**Markdown brut (marqué avec `·` pour montrer les espaces finaux) :**

````markdown
<!-- Cassé : 2 espaces après "workers" et bloc sans langage -->
Redémarrez les workers··
après la rotation des secrets.

```
systemctl restart worker.service
```

<!-- Corrigé : aucun espace superflu et langage bash déclaré -->
Redémarrez les workers après la rotation des secrets.

```bash
systemctl restart worker.service
```
````

**Rendu observé (cassé puis corrigé) :**

Cassé :
> Redémarrez les workers  
> après la rotation des secrets.

Corrigé :
> Redémarrez les workers après la rotation des secrets.

```bash
systemctl restart worker.service
```

### Longueur de ligne (`MD013`) et retours à la ligne sémantiques

Couper mécaniquement chaque paragraphe à 80 colonnes oblige à réindenter tout le bloc dès qu'un mot change, ce qui pollue les revues de code. Placer une phrase ou une proposition logique par ligne (Semantic Line Breaks) produit un HTML identique tout en limitant chaque modification à une seule ligne dans Git.

**Markdown brut (retours à la ligne sémantiques) :**

```markdown
Redis écrit ses journaux sur disque chaque seconde lorsque appendfsync est activé.
Si le nœud primaire tombe pendant un pic de trafic, un réplica prend le relais en cinq secondes.
Les clients se reconnectent automatiquement avec un délai exponentiel.
```

**Rendu observé (le navigateur fusionne les retours simples en un paragraphe unique) :**

Redis écrit ses journaux sur disque chaque seconde lorsque appendfsync est activé.
Si le nœud primaire tombe pendant un pic de trafic, un réplica prend le relais en cinq secondes.
Les clients se reconnectent automatiquement avec un délai exponentiel.

**Diff Git obtenu en changeant "cinq" en "trois" :**

```diff
 Redis écrit ses journaux sur disque chaque seconde lorsque appendfsync est activé.
-Si le nœud primaire tombe pendant un pic de trafic, un réplica prend le relais en cinq secondes.
+Si le nœud primaire tombe pendant un pic de trafic, un réplica prend le relais en trois secondes.
 Les clients se reconnectent automatiquement avec un délai exponentiel.
```

### HTML autorisé (`MD033`)

Un lint strict rejette le HTML brut par défaut parce que les balises `<div>` nuisent à la portabilité. Autoriser une liste restreinte de balises sémantiques (`details`, `summary`, `kbd`, `picture`, `source`) permet de garder des blocs repliables et raccourcis clavier valides en CI.

**Markdown brut :**

```markdown
Appuyez sur <kbd>Ctrl</kbd> + <kbd>C</kbd> pour arrêter le serveur local.

<details>
<summary>Afficher les ports par défaut</summary>

- API HTTP : `8080`
- Métriques : `9090`

</details>
```

**Rendu observé :**

Appuyez sur <kbd>Ctrl</kbd> + <kbd>C</kbd> pour arrêter le serveur local.

<details>
<summary>Afficher les ports par défaut</summary>

- API HTTP : `8080`
- Métriques : `9090`

</details>

### Fichier `.markdownlint.json` prêt à l'emploi

Placez ce fichier à la racine du dépôt et lancez `npx markdownlint-cli2 "**/*.md"` en local ou dans GitHub Actions :

```json
{
  "default": true,
  "MD001": true,
  "MD009": { "br_spaces": 0 },
  "MD013": false,
  "MD022": true,
  "MD031": true,
  "MD033": {
    "allowed_elements": ["details", "summary", "kbd", "picture", "source"]
  },
  "MD040": true
}
```

Désactiver `MD013` autorise les retours à la ligne sémantiques sans faux positifs sur les URL ou phrases longues. Régler `br_spaces: 0` sur `MD009` interdit les espaces finaux accidentels, car une balise `<br>` ou un antislash final (`\`) suffit pour un saut de ligne volontaire.

---

## 2. Accessibilité et typographie propre

Les lecteurs d'écran, outils clavier et navigateurs en terminal s'appuient sur la structure explicite du Markdown.

### Textes de liens descriptifs

Les lecteurs d'écran parcourent souvent la page via l'index des liens. Une formule générique comme "cliquez ici" ou "en savoir plus" masque la destination du lien hors contexte.

**Markdown brut :**

```markdown
<!-- Peu accessible -->
Pour les règles du frontmatter YAML, [cliquez ici](../05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md#1-le-frontmatter-yaml).

<!-- Accessible -->
Consultez [les règles du frontmatter YAML](../05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md#1-le-frontmatter-yaml) avant d'ajouter des métadonnées.
```

**Rendu observé :**

Consultez [les règles du frontmatter YAML](../05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md#1-le-frontmatter-yaml) avant d'ajouter des métadonnées.

### Attributs `alt` obligatoires sur les images (`MD045`)

Toute image informative ou diagramme doit porter une description `alt` précise entre crochets (`![description](chemin)`). Une icône purement décorative reçoit un texte alternatif vide (`![](chemin)`), tandis qu'un schéma technique résume ce qu'il représente.

**Markdown brut :**

```markdown
![Chaîne Docs-as-Code allant d'un fichier .md source au parseur et linter vers le web, les slides et le PDF](../../assets/markdown-workflow.svg)
```

**Rendu observé :**

![Chaîne Docs-as-Code allant d'un fichier .md source au parseur et linter vers le web, les slides et le PDF](../../assets/markdown-workflow.svg)

### En-têtes de tableaux explicites

Un tableau Markdown exige une ligne d'en-tête au-dessus du séparateur (`| --- |`). Des cellules d'en-tête vides privent les technologies d'assistance du contexte de colonne lors de la lecture des lignes.

**Markdown brut :**

```markdown
| Règle | Rôle | Réglage conseillé |
| --- | --- | --- |
| `MD001` | Interdire les sauts de niveau de titre | Activée |
| `MD040` | Exiger le langage des blocs de code | Activée |
```

**Rendu observé :**

| Règle | Rôle | Réglage conseillé |
| --- | --- | --- |
| `MD001` | Interdire les sauts de niveau de titre | Activée |
| `MD040` | Exiger le langage des blocs de code | Activée |

---

## 3. Chaînes de publication depuis une source `.md` unique

Un même fichier Markdown propre peut produire des diapositives, des manuels imprimables et des formulaires GitHub.

### Diaporamas avec Marp

Marp compile des fichiers Markdown en présentations HTML, PDF ou PowerPoint. L'option `marp: true` dans le frontmatter YAML transforme chaque ligne `---` en séparation de diapositive et les commentaires HTML (`<!-- ... -->`) en notes d'orateur.

**Source Marp brute (`presentation-archi.md`) :**

````markdown
---
marp: true
theme: default
paginate: true
footer: "Ingénierie Plateforme • 2026"
---

<!-- _class: lead -->
<!-- _paginate: false -->

# Docs-as-Code en pratique

Publier une documentation technique fiable depuis Git

<!-- Note orateur : Commencer par le coût d'un wiki obsolète à l'onboarding. -->

---

## Pourquoi linter le Markdown en CI ?

- Détecte les `<details>` cassés et blocs non fermés avant fusion
- Garde des diffs de PR lisibles grâce aux retours à la ligne sémantiques
- Vérifie automatiquement les liens relatifs et attributs `alt`

<!-- Note orateur : Montrer l'exemple de diff sur une ligne à la slide suivante. -->
````

**Aperçu du rendu (deux diapositives générées par `npx @marp-team/marp-cli presentation-archi.md --pdf`) :**

> **Diapositive 1 (mise en page titre, numéro masqué par `_paginate: false`) :**
>
> # Docs-as-Code en pratique
>
> Publier une documentation technique fiable depuis Git
>
> *(Note d'orateur masquée : Commencer par le coût d'un wiki obsolète à l'onboarding.)*

> **Diapositive 2 (mise en page standard, pied de page + numéro `2`) :**
>
> ## Pourquoi linter le Markdown en CI ?
>
> - Détecte les `<details>` cassés et blocs non fermés avant fusion
> - Garde des diffs de PR lisibles grâce aux retours à la ligne sémantiques
> - Vérifie automatiquement les liens relatifs et attributs `alt`
>
> *(Note d'orateur masquée : Montrer l'exemple de diff sur une ligne à la slide suivante.)*

### Exports CLI avec Pandoc

Pandoc convertit un fichier Markdown standard en PDF, Word (`.docx`), EPUB ou HTML autonome depuis le terminal.

**Commandes CLI brutes :**

```bash
# Export PDF avec table des matières générée
pandoc guide-architecture.md -o guide-architecture.pdf --pdf-engine=xelatex --toc

# Export Word selon un modèle graphique interne
pandoc guide-architecture.md -o guide-architecture.docx --reference-doc=modele-entreprise.docx

# Export EPUB pour liseuse
pandoc guide-architecture.md -o guide-architecture.epub --metadata title="Guide d'architecture"

# Export HTML autonome avec sommaire et coloration syntaxique
pandoc guide-architecture.md -s --toc -o guide-architecture.html
```

**Comportement du rendu :**

L'option `--toc` parcourt la hiérarchie `H1`/`H2`/`H3` (ce qui rend la règle `MD001` indispensable) et insère un sommaire cliquable en tête du PDF ou du HTML généré :

> **Table des matières (générée par Pandoc `--toc`) :**
> 1. Service Worker
>    1.1 Options de démarrage
>    1.2 Contrôles de santé

### Modèles GitHub de Pull Request et d'Issue

GitHub préremplit les Pull Requests et les nouvelles issues lorsqu'il trouve `.github/PULL_REQUEST_TEMPLATE.md` et `.github/ISSUE_TEMPLATE/bug_report.md`. Les modèles d'issue utilisent le frontmatter YAML pour pré-remplir les étiquettes et le titre dans l'interface web.

**Source brute (`.github/ISSUE_TEMPLATE/bug_report.md`) :**

````markdown
---
name: Signalement de bug
about: Signaler un comportement anormal ou un bug de rendu reproductible
title: "[Bug] : "
labels: bug, triage
assignees: ""
---

## Résumé

Décrivez clairement le comportement inattendu.

## Étapes de reproduction

1. Exécuter la commande `...`
2. Observer la sortie

## Environnement

- OS :
- Version CLI :
````

**Rendu observé à l'ouverture d'une nouvelle issue :**

| name | about | title | labels | assignees |
| --- | --- | --- | --- | --- |
| Signalement de bug | Signaler un comportement anormal ou un bug de rendu reproductible | [Bug] :  | bug, triage | |

## Résumé

Décrivez clairement le comportement inattendu.

## Étapes de reproduction

1. Exécuter la commande `...`
2. Observer la sortie

## Environnement

- OS :
- Version CLI :

---

## 4. Mini-Projet 6 : Audit de correction, jeu de slides Marp et modèle de PR

Traitez les deux volets ci-dessous à partir des données brutes.

### Texte brut de départ

````text
=== PARTIE A : EXTRAIT CASSÉ À DIAGNOSTIQUER ET CORRIGER (10 BUGS) ===
Note : la ligne 7 ci-dessous ("Validez les jetons  ") se termine volontairement par deux espaces.

# Guide Proxy Edge
#### Routage des requêtes
Vérifiez le TLS amont avant d'ouvrir le trafic externe.
---
## Configuration de l'environnement
Définissez le port d'écoute dans config.json.
Validez les jetons  
avant de recharger les workers.
Exécutez le contrôle de santé :
```
curl -s http://localhost:8080/healthz
```
Inspectez ensuite la réponse JSON ci-dessous.
<details>
<summary>Exemple de réponse JSON</summary>
```json
{ "status": "ok", "uptime_sec": 412 }
```
</details>
Les offres commencent à $12/mois et plafonnent à $48/mois en facturation entreprise.
Pour la syntaxe du frontmatter YAML, [cliquez ici](../05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md#1-le-frontmatter-yaml).
![](../../assets/markdown-workflow.svg)

=== PARTIE B : NOTES POUR UN DECK MARP DE 5 SLIDES + MODÈLE DE PR ===
Titre du deck : Plan de déploiement Docs-as-Code
Thème : default, paginate: true, footer: "Ingénierie Docs • T2 2026"
Diapositives attendues :
1. Couverture (mise en page lead, sans numéro de page) : Plan de déploiement Docs-as-Code, sous-titre "Qualité Markdown unifiée et publication multi-formats"
2. Problème : des wikis non lintés dérivent du code, diffs illisibles, attributs alt absents
3. Garde-fou qualité : contrôle markdownlint en CI + retours sémantiques + alertes GFM
4. Publication multi-cibles : une source .md -> GitHub + slides Marp + PDF/HTML Pandoc
5. Checklist T2 : activer .markdownlint.json, ajouter le modèle de PR, migrer les 5 premiers runbooks (inclure des notes orateur sur au moins 3 diapositives)

Modèle de PR attendu (.github/PULL_REQUEST_TEMPLATE.md) :
Sections : Résumé, Type de changement (cases à cocher Documentation, Correctif, Fonctionnalité), Liste de contrôle (markdownlint valide, liens relatifs testés, texte alt vérifié) et référence d'issue liée.
````

### Liste des exigences

1. **Diagnostic Partie A :** Identifiez et listez les **10 erreurs distinctes** du texte brut (`MD001`, piège de titre Setext, `MD022`, `MD031`, `MD040`, espaces finaux `MD009`, espacement `<details>`, collision mathématique `$`, texte de lien non accessible, attribut `alt` manquant `MD045`).
2. **Correction Partie A :** Réécrivez le document avec des retours à la ligne sémantiques, une hiérarchie de titres valide, des signes dollar échappés (`\$12` et `\$48`), un lien descriptif, un attribut `alt` complet et des lignes vides autour des titres, blocs de code et contenus `<details>`.
3. **Deck Marp Partie B :** Rédigez une présentation complète de **5 diapositives** (`marp: true`, `paginate: true`, séparateurs `---`, `_class: lead` et `_paginate: false` sur la diapositive 1, notes orateur `<!-- ... -->`).
4. **Modèle de PR Partie B :** Rédigez un fichier `.github/PULL_REQUEST_TEMPLATE.md` concis utilisant des listes de tâches (`- [ ]`).

Comparez votre travail avec le corrigé complet dans [./solution_06.md](./solution_06.md).

---

[<< Jour 5](../05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md) | [🏠 Accueil](../README.md) | [Jour 7 >>](../07_Jour_Capstone_Documentation_OpenSource/README.md)
