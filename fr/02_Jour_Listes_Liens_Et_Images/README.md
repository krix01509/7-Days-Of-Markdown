[🇬🇧 English](../../02_Day_Lists_Links_Images/README.md) | **🇫🇷 Français**

[<< Jour 1](../01_Jour_Essentiel_Du_Texte/README.md) | [🏠 Accueil](../README.md) | [Jour 3 >>](../03_Jour_Tableaux_Et_GFM/README.md)

---

# Jour 2 : Listes, liens, ancres et images

Temps estimé : ~35 min

À l'issue de cette leçon, vous saurez :

- Construire des listes à puces, ordonnées et imbriquées contenant des blocs de code sans casser la numérotation.
- Créer des listes de tâches GitHub Flavored Markdown (GFM) pour le suivi de tickets et les guides de démarrage.
- Écrire des liens en ligne, des chemins relatifs de dépôt, des ancres de titres, des liens par référence et des liens automatiques.
- Intégrer des images locales avec un texte alternatif descriptif et créer des badges cliquables.

---

## 1. Listes à puces et listes numérotées

### Listes à puces

Démarrez chaque ligne par `-`, `*` ou `+` suivi d'une espace pour produire une liste à puces. Adoptez `-` de manière constante dans tout votre dépôt : cela évite la confusion visuelle avec l'italique (`*texte*`) et empêche les alertes de `markdownlint` sur les marqueurs mélangés.

Source Markdown :

```markdown
- Lire le README du projet
- Configurer les variables d'environnement
- Lancer la suite de tests
```

Rendu :

- Lire le README du projet
- Configurer les variables d'environnement
- Lancer la suite de tests

### Listes numérotées et point de départ personnalisé

Utilisez `1.`, `2.`, `3.` pour des étapes ordonnées. CommonMark accepte aussi `1.` sur chaque ligne et calcule les numéros au rendu. Répéter `1.` limite la taille des diffs Git quand on ajoute ou déplace une étape dans un long mode opératoire, tandis qu'une numérotation explicite (`1.`, `2.`, `3.`) facilite la lecture directe du fichier `.md` brut sur de petites listes.

Commencer une liste par un nombre différent de `1` (comme `3.`) démarre le compteur à cette valeur.

Source Markdown :

```markdown
Numérotation automatique :

1. Cloner le dépôt
1. Installer les dépendances
1. Démarrer le serveur local

Reprise à l'étape 3 :

3. Appliquer les migrations SQL
4. Charger les données de test
5. Ouvrir l'interface d'administration
```

Rendu :

Numérotation automatique :

1. Cloner le dépôt
1. Installer les dépendances
1. Démarrer le serveur local

Reprise à l'étape 3 :

3. Appliquer les migrations SQL
4. Charger les données de test
5. Ouvrir l'interface d'administration

## 2. Listes imbriquées et blocs intégrés

Pour imbriquer une sous-liste, un paragraphe, une citation ou un bloc de code dans un élément parent, indentez le contenu enfant jusqu'à la colonne où commence le texte de l'élément parent :

- Sous `- élément`, le marqueur `- ` occupe 2 caractères : indentez de 2 espaces.
- Sous `1. élément`, le marqueur `1. ` occupe 3 caractères : indentez de 3 espaces (4 espaces sous `10. élément`).

Si vous oubliez d'indenter un bloc de code délimité dans une liste numérotée, CommonMark referme la liste et repart à `1` sur le `1.` suivant.

Numérotation cassée (le bloc non indenté interrompt la liste) :

````markdown
1. Installer l'outil en ligne de commande.

```bash
pip install md-toolkit
```

1. Vérifier la version installée.
````

Rendu :

1. Installer l'outil en ligne de commande.

```bash
pip install md-toolkit
```

1. Vérifier la version installée.

Numérotation conservée (l'indentation de 3 espaces garde le bloc et la citation dans l'étape 1) :

````markdown
1. Installer l'outil en ligne de commande.

   ```bash
   pip install md-toolkit
   ```

   > Vérifiez que Python 3.10 ou plus récent est actif dans votre terminal.

   - Compatible Linux et macOS
   - Fonctionne dans un environnement virtuel

1. Vérifier la version installée.
````

Rendu :

1. Installer l'outil en ligne de commande.

   ```bash
   pip install md-toolkit
   ```

   > Vérifiez que Python 3.10 ou plus récent est actif dans votre terminal.

   - Compatible Linux et macOS
   - Fonctionne dans un environnement virtuel

1. Vérifier la version installée.

## 3. Listes de tâches

GitHub Flavored Markdown transforme `- [ ]` et `- [x]` en cases à cocher. Laissez une espace dans `[ ]` pour les tâches ouvertes et un `x` minuscule dans `[x]` pour les tâches terminées, suivis d'une espace avant le libellé.

Dans les Issues et Pull Requests GitHub, ces cases sont interactives : cliquer dessus met à jour le fichier source Markdown et actualise le compteur d'avancement du ticket.

Source Markdown :

```markdown
- [x] Créer un fork du dépôt
- [x] Installer Node.js 20 et `markdownlint-cli2`
  - [x] Vérifier `node --version`
  - [ ] Ajouter le hook pre-commit
- [ ] Ouvrir une pull request pour les exercices du Jour 2
```

Rendu :

- [x] Créer un fork du dépôt
- [x] Installer Node.js 20 et `markdownlint-cli2`
  - [x] Vérifier `node --version`
  - [ ] Ajouter le hook pre-commit
- [ ] Ouvrir une pull request pour les exercices du Jour 2

## 4. Liens et ancres internes

### Liens en ligne et liens relatifs dans un dépôt

Un lien en ligne suit la syntaxe `[libellé](url "titre optionnel")`. Rédigez des libellés explicites décrivant la destination plutôt que `"cliquez ici"`, et n'ajoutez un titre entre guillemets que lorsqu'une infobulle apporte une précision utile.

Dans un dépôt Git, utilisez des chemins relatifs (`./fichier.md`, `../dossier/README.md`) au lieu d'URL complètes `https://github.com/...`. Les chemins relatifs restent valides sur les branches, les forks et les clones locaux.

Source Markdown :

```markdown
Consultez la [spécification CommonMark](https://spec.commonmark.org/ "Spécification officielle CommonMark").

Relisez le [Jour 1 : L'essentiel du texte](../01_Jour_Essentiel_Du_Texte/README.md) ou ouvrez la [solution du Jour 2](./solution_02.md).
```

Rendu :

Consultez la [spécification CommonMark](https://spec.commonmark.org/ "Spécification officielle CommonMark").

Relisez le [Jour 1 : L'essentiel du texte](../01_Jour_Essentiel_Du_Texte/README.md) ou ouvrez la [solution du Jour 2](./solution_02.md).

### Ancres internes vers les titres

GitHub génère automatiquement un identifiant `#ancre` pour chaque titre en appliquant quatre règles :

1. Passer toutes les lettres en minuscules (en conservant les lettres accentuées comme `é`, `à`, `ê` sur GitHub).
2. Remplacer chaque espace par un tiret `-`.
3. Supprimer la ponctuation sauf les tirets `-` et les tirets bas `_`. Comme les espaces deviennent des tirets, un signe `:` ou `&` entouré d'espaces disparaît et laisse deux tirets consécutifs `--` (par exemple `Tableaux & GFM` donne `#tableaux--gfm`).
4. Ajouter `-1`, `-2`, etc. lorsqu'un même titre apparaît plusieurs fois dans le fichier (`#aperçu`, `#aperçu-1`).

Exemples de conversion vers un slug GitHub :

```text
## Installation locale        -> #installation-locale
## API v2 : Auth (Linux)      -> #api-v2--auth-linux
## Tableaux & GFM             -> #tableaux--gfm
## snake_case_config          -> #snake_case_config
```

Liens d'ancres actifs pointant vers les titres de cette leçon :

```markdown
Aller directement aux [Listes de tâches](#3-listes-de-tâches), voir les [Images et badges cliquables](#5-images-et-badges-cliquables) ou revenir au [début de la leçon](#jour-2--listes-liens-ancres-et-images).
```

Rendu :

Aller directement aux [Listes de tâches](#3-listes-de-tâches), voir les [Images et badges cliquables](#5-images-et-badges-cliquables) ou revenir au [début de la leçon](#jour-2--listes-liens-ancres-et-images).

### Liens par référence

Les liens par référence sortent les URL longues des paragraphes pour les regrouper en fin de section ou de document. Écrivez `[libellé][id]` dans le texte (ou `[libellé][]` si le libellé sert aussi d'identifiant) puis déclarez `[id]: url "titre optionnel"` plus bas.

Source Markdown :

```markdown
Validez vos fichiers selon la [spécification GFM][gfm] et vérifiez la syntaxe avec [markdownlint][].

[gfm]: https://github.github.com/gfm/ "Spécification GitHub Flavored Markdown"
[markdownlint]: https://github.com/DavidAnson/markdownlint
```

Rendu :

Validez vos fichiers selon la [spécification GFM][gfm] et vérifiez la syntaxe avec [markdownlint][].

[gfm]: https://github.github.com/gfm/ "Spécification GitHub Flavored Markdown"
[markdownlint]: https://github.com/DavidAnson/markdownlint

### Liens automatiques

Encadrez une URL brute ou une adresse e-mail avec des chevrons (`<...>`) pour l'afficher en clair tout en la rendant cliquable. Les chevrons fonctionnent dans tous les analyseurs CommonMark et évitent qu'un point final de phrase soit absorbé dans le lien.

Source Markdown :

```markdown
Visitez <https://commonmark.org> ou écrivez à <docs@example.com>.
```

Rendu :

Visitez <https://commonmark.org> ou écrivez à <docs@example.com>.

## 5. Images et badges cliquables

Une image reprend la syntaxe du lien précédée d'un point d'exclamation `!` : `![texte alternatif](chemin "titre optionnel")`. Privilégiez des chemins relatifs vers des ressources stockées dans le dépôt pour éviter les images cassées lors de la disparition d'un serveur externe.

Rédigez un texte alternatif (`alt`) qui décrit le contenu réel du schéma. Les lecteurs d'écran le lisent à voix haute et GitHub l'affiche si le fichier ne charge pas.

Source Markdown :

```markdown
![Flux Docs-as-Code : source .md traitée par un analyseur CommonMark et markdownlint vers GitHub, documentation web, diapositives Marp et PDF](../../assets/markdown-workflow.svg)
```

Rendu :

![Flux Docs-as-Code : source .md traitée par un analyseur CommonMark et markdownlint vers GitHub, documentation web, diapositives Marp et PDF](../../assets/markdown-workflow.svg)

Pour rendre un badge ou une image cliquable, imbriquez la syntaxe d'image à l'intérieur des crochets d'un lien Markdown classique : `[![alt](chemin-image)](url-cible)`.

Source Markdown :

```markdown
[![markdown: mastered](../../assets/badge-sample.svg)](../README.md "Retour à l'accueil du cours")
```

Rendu :

[![markdown: mastered](../../assets/badge-sample.svg)](../README.md "Retour à l'accueil du cours")

## 6. Mini-projet 2 : Checklist d'onboarding développeur et liens d'architecture

Transformez ces notes brutes en un guide de démarrage structuré contenant des cases à cocher, une commande shell correctement indentée dans une liste numérotée, des liens relatifs, un sommaire interne par ancres et des schémas locaux.

````text
Guide d'onboarding développeur

[Ajouter le badge cliquable ../../assets/badge-sample.svg pointant vers ../README.md]

Sommaire rapide :
- Checklist de validation
- Installation locale
- Architecture
- Documentation du projet
- Ressources externes

Checklist de validation
[fait] Demander l'accès à l'organisation GitHub
[fait] Cloner le dépôt 7-Days-Of-Markdown
[a_faire] Configurer le linter Markdown en local
[a_faire] Vérifier l'aperçu SVG dans l'éditeur

Installation locale
Étape 1 : Vérifier l'installation de Node.js et cloner le projet.
  Note : Git 2.40 ou plus récent évite les erreurs de chemin sous Linux et macOS.
Étape 2 : Installer markdownlint-cli2 globalement puis lancer une vérification sur le Jour 1.
  Commande à placer dans l'étape 2 :
  npm install -g markdownlint-cli2
  markdownlint-cli2 "fr/01_Jour_Essentiel_Du_Texte/*.md"
  Astuce dans l'étape 2 : Exécutez cette commande depuis la racine du dépôt pour résoudre les liens relatifs.
Étape 3 : Passer en revue les tâches restantes avant d'ouvrir votre pull request.

Architecture
Notre chaîne docs-as-code transforme des fichiers .md en pages web, diapositives et documents PDF.
[Insérer ../../assets/markdown-workflow.svg avec un texte alternatif précis]

Documentation du projet
- Accueil du cours -> ../README.md
- Leçon Jour 1 -> ../01_Jour_Essentiel_Du_Texte/README.md
- Leçon Jour 2 -> ./README.md
- Leçon Jour 3 -> ../03_Jour_Tableaux_Et_GFM/README.md
- Licence du projet -> ../../LICENSE

Ressources externes
Utiliser des liens par référence dans le texte pour :
- Spécification CommonMark : https://spec.commonmark.org/
- Spécification GitHub Flavored Markdown : https://github.github.com/gfm/
- markdownlint : https://github.com/DavidAnson/markdownlint
Questions ? Écrire à onboarding@example.com (lien automatique) ou consulter https://commonmark.org (lien automatique).
````

### Cahier des charges

- [ ] Placer le badge cliquable `badge-sample.svg` juste sous le titre H1, avec un lien vers `../README.md`.
- [ ] Créer un sommaire interne avec des ancres `#slug` correspondant exactement à chaque titre `##`.
- [ ] Convertir l'état d'avancement de l'onboarding en liste de tâches GFM (`- [x]` et `- [ ]`).
- [ ] Rédiger l'installation locale en liste numérotée continue (`1.`, `2.`, `3.`) intégrant une sous-puce, un bloc délimité `bash` et une citation dans l'étape 2 sans casser le compteur sur l'étape 3.
- [ ] Intégrer `../../assets/markdown-workflow.svg` avec un texte alternatif décrivant les trois étapes du flux.
- [ ] Utiliser des liens relatifs pour la documentation du dépôt, des liens par référence (`[libellé][id]`) pour les trois spécifications externes et des chevrons `<...>` pour l'e-mail et l'URL nue.

Comparez votre résultat avec la solution commentée dans [./solution_02.md](./solution_02.md).

---

[<< Jour 1](../01_Jour_Essentiel_Du_Texte/README.md) | [🏠 Accueil](../README.md) | [Jour 3 >>](../03_Jour_Tableaux_Et_GFM/README.md)
