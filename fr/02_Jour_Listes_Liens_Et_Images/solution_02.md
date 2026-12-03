[🇬🇧 English](../../02_Day_Lists_Links_Images/solution_02.md) | **🇫🇷 Français**

[<< Retour à la leçon Jour 2](./README.md) | [🏠 Accueil](../README.md) | [Jour 3 >>](../03_Jour_Tableaux_Et_GFM/README.md)

---

# Solution Jour 2 : Checklist d'onboarding développeur et liens d'architecture

## Partie 1 : Document rendu

---

# Guide d'onboarding développeur

[![markdown: mastered](../../assets/badge-sample.svg)](../README.md "Retour à l'accueil du cours")

## Sommaire

- [Checklist de validation](#checklist-de-validation)
- [Installation locale](#installation-locale)
- [Architecture](#architecture)
- [Documentation du projet](#documentation-du-projet)
- [Ressources externes](#ressources-externes)

## Checklist de validation

- [x] Demander l'accès à l'organisation GitHub
- [x] Cloner le dépôt `7-Days-Of-Markdown`
- [ ] Configurer le linter Markdown en local
- [ ] Vérifier l'aperçu SVG dans l'éditeur

## Installation locale

1. Vérifier l'installation de Node.js et cloner le projet.

   - Git 2.40 ou plus récent évite les erreurs de chemin sous Linux et macOS.

2. Installer `markdownlint-cli2` globalement puis lancer une vérification sur le Jour 1.

   ```bash
   npm install -g markdownlint-cli2
   markdownlint-cli2 "fr/01_Jour_Essentiel_Du_Texte/*.md"
   ```

   > Exécutez cette commande depuis la racine du dépôt pour résoudre les liens relatifs.

3. Passer en revue les tâches restantes avant d'ouvrir votre pull request.

## Architecture

Notre chaîne docs-as-code transforme des fichiers `.md` en pages web, diapositives et documents PDF.

![Flux Docs-as-Code : .md Source passe par Parser / Linter (CommonMark, GFM, markdownlint, Pandoc) vers Outputs (GitHub, Web Docs, Marp Slides, PDF)](../../assets/markdown-workflow.svg)

## Documentation du projet

- [Accueil du cours](../README.md)
- [Jour 1 : L'essentiel du texte et les blocs de code](../01_Jour_Essentiel_Du_Texte/README.md)
- [Jour 2 : Listes, liens, ancres et images](./README.md)
- [Jour 3 : Tableaux et GFM](../03_Jour_Tableaux_Et_GFM/README.md)
- [Licence du projet](../../LICENSE)

## Ressources externes

Les règles de mise en forme suivent la [spécification CommonMark][commonmark] et la [spécification GitHub Flavored Markdown][gfm], contrôlées localement avec [markdownlint][linter].

Adressez vos questions d'accueil à <onboarding@example.com> ou parcourez l'aide syntaxique sur <https://commonmark.org>.

[commonmark]: https://spec.commonmark.org/ "Spécification CommonMark"
[gfm]: https://github.github.com/gfm/ "Spécification GitHub Flavored Markdown"
[linter]: https://github.com/DavidAnson/markdownlint "Référence des règles markdownlint"

---

## Partie 2 : Code source Markdown complet

````markdown
# Guide d'onboarding développeur

[![markdown: mastered](../../assets/badge-sample.svg)](../README.md "Retour à l'accueil du cours")

## Sommaire

- [Checklist de validation](#checklist-de-validation)
- [Installation locale](#installation-locale)
- [Architecture](#architecture)
- [Documentation du projet](#documentation-du-projet)
- [Ressources externes](#ressources-externes)

## Checklist de validation

- [x] Demander l'accès à l'organisation GitHub
- [x] Cloner le dépôt `7-Days-Of-Markdown`
- [ ] Configurer le linter Markdown en local
- [ ] Vérifier l'aperçu SVG dans l'éditeur

## Installation locale

1. Vérifier l'installation de Node.js et cloner le projet.

   - Git 2.40 ou plus récent évite les erreurs de chemin sous Linux et macOS.

2. Installer `markdownlint-cli2` globalement puis lancer une vérification sur le Jour 1.

   ```bash
   npm install -g markdownlint-cli2
   markdownlint-cli2 "fr/01_Jour_Essentiel_Du_Texte/*.md"
   ```

   > Exécutez cette commande depuis la racine du dépôt pour résoudre les liens relatifs.

3. Passer en revue les tâches restantes avant d'ouvrir votre pull request.

## Architecture

Notre chaîne docs-as-code transforme des fichiers `.md` en pages web, diapositives et documents PDF.

![Flux Docs-as-Code : .md Source passe par Parser / Linter (CommonMark, GFM, markdownlint, Pandoc) vers Outputs (GitHub, Web Docs, Marp Slides, PDF)](../../assets/markdown-workflow.svg)

## Documentation du projet

- [Accueil du cours](../README.md)
- [Jour 1 : L'essentiel du texte et les blocs de code](../01_Jour_Essentiel_Du_Texte/README.md)
- [Jour 2 : Listes, liens, ancres et images](./README.md)
- [Jour 3 : Tableaux et GFM](../03_Jour_Tableaux_Et_GFM/README.md)
- [Licence du projet](../../LICENSE)

## Ressources externes

Les règles de mise en forme suivent la [spécification CommonMark][commonmark] et la [spécification GitHub Flavored Markdown][gfm], contrôlées localement avec [markdownlint][linter].

Adressez vos questions d'accueil à <onboarding@example.com> ou parcourez l'aide syntaxique sur <https://commonmark.org>.

[commonmark]: https://spec.commonmark.org/ "Spécification CommonMark"
[gfm]: https://github.github.com/gfm/ "Spécification GitHub Flavored Markdown"
[linter]: https://github.com/DavidAnson/markdownlint "Référence des règles markdownlint"
````

## Partie 3 : Points techniques à retenir

- Indenter la sous-puce, le bloc `bash` et la citation de trois espaces les aligne sous le texte de `1. ` et `2. ` ; l'étape 3 conserve ainsi le numéro `3.` au lieu de redémarrer à `1.`.
- Dans le dossier `fr/02_Jour_Listes_Liens_Et_Images/`, les ressources situées à la racine comme `assets/` et `LICENSE` demandent de remonter de deux niveaux (`../../assets/...` et `../../LICENSE`), alors que les leçons françaises voisines restent à un niveau (`../`).
- Regrouper les URL externes en fin de document avec des liens par référence (`[spécification CommonMark][commonmark]`) garde les paragraphes faciles à relire dans un éditeur texte et évite de dupliquer les adresses.
- Imbriquer `![markdown: mastered](../../assets/badge-sample.svg)` dans `[...](../README.md)` crée un badge cliquable en pur Markdown sans recourir aux balises HTML `<a>` et `<img>`.
- Rédiger un attribut `alt` précis sur `markdown-workflow.svg` décrit les trois étapes du pipeline aux lecteurs d'écran et reste lisible si l'image ne s'affiche pas.

---

[<< Retour à la leçon Jour 2](./README.md) | [🏠 Accueil](../README.md) | [Jour 3 >>](../03_Jour_Tableaux_Et_GFM/README.md)
