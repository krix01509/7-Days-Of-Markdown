[🇬🇧 English](../../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md) | **🇫🇷 Français**

[<< Jour 4](../04_Jour_Mermaid_Maths_Et_HTML/README.md) | [🏠 Accueil](../README.md) | [Jour 6 >>](../06_Jour_Qualite_Slides_Et_Publication/README.md)

# Jour 5 : Frontmatter YAML, PKM et Docs-as-Code

**Durée estimée :** ~40 minutes

## Objectifs d'apprentissage

- Placer un bloc de frontmatter YAML à la ligne 1 pour que GitHub et les générateurs de sites statiques analysent les métadonnées sans erreur.
- Lire et écrire la syntaxe des outils PKM (Obsidian, Logseq) : liens wiki, inclusions de blocs, étiquettes imbriquées et encarts pliables.
- Utiliser les extensions Docs-as-Code (Docusaurus, MkDocs Material, VitePress, Astro Starlight) comme les admonitions et les composants MDX.
- Garder des documents techniques portables entre Git, Obsidian et un portail web sans enfermement propriétaire.

---

## 1. Le frontmatter YAML

Markdown gère la structure et le texte d'une page, tandis que les générateurs de sites statiques (Hugo, Jekyll, Astro) et les logiciels de prise de notes ont besoin de métadonnées structurées : date de publication, slug d'URL, auteurs ou statut brouillon. Le frontmatter YAML place ces champs en tête du fichier `.md`, entre deux lignes composées exactement de trois tirets (`---`).

Le délimiteur ouvrant `---` doit obligatoirement se trouver à la **ligne 1, colonne 1**. Une ligne vide, un titre ou un commentaire HTML avant ce bloc empêche son analyse.

### Markdown brut (dès la ligne 1 de `session-migration.md`)

````markdown
---
title: Migration du stockage de sessions vers Redis
date: 2026-03-18
slug: /adr/014-redis-session-store
draft: false
authors:
  - nadia-kone
  - samir-patel
tags:
  - architecture
  - redis
  - performance
---

# Migration du stockage de sessions vers Redis

La contention d'écriture sur la base principale a chuté de 65 % après la sortie des sessions éphémères hors de PostgreSQL.
````

### Rendu sur GitHub

Lorsque le frontmatter YAML commence bien à la ligne 1, GitHub le transforme en tableau de métadonnées au-dessus du contenu. Les générateurs de sites statiques masquent ce bloc dans la page finale et exploitent ses champs pour remplir la balise `<title>`, classer les articles par `date`, créer des pages de tags et ignorer les fichiers marqués `draft: true` lors du build de production.

| title | date | slug | draft | authors | tags |
| --- | --- | --- | --- | --- | --- |
| Migration du stockage de sessions vers Redis | 2026-03-18 | /adr/014-redis-session-store | false | nadia-kone, samir-patel | architecture, redis, performance |

# Migration du stockage de sessions vers Redis

La contention d'écriture sur la base principale a chuté de 65 % après la sortie des sessions éphémères hors de PostgreSQL.

### Le piège de la ligne 1

Un commentaire HTML ou un titre placé avant le premier `---` transforme le frontmatter en texte brut ou en titre Setext H2 sur la page publiée.

**Markdown brut (frontmatter cassé) :**

````markdown
<!-- brouillon interne -->
---
title: Métadonnées cassées
date: 2026-03-18
---
````

**Rendu sur GitHub :**

<!-- brouillon interne -->
---
title: Métadonnées cassées
date: 2026-03-18
---

Comme la ligne 1 contient un commentaire HTML, GitHub affiche le premier `---` comme une ligne horizontale, imprime `title: Métadonnées cassées` en texte normal et transforme `date: 2026-03-18` en titre H2 Setext à cause du `---` collé juste dessous.

> [!TIP]
> Entourez de guillemets toute valeur YAML contenant deux-points suivis d'un espace (par exemple `title: "ADR-014 : Stockage de sessions Redis"`). Sans guillemets, Hugo, Jekyll et l'analyseur GitHub rejettent le YAML.

---

## 2. Syntaxes PKM : Obsidian, Logseq et Zettelkasten

Les outils de gestion des connaissances personnelles (PKM) exploitent un dossier de fichiers Markdown comme un graphe. Obsidian et Logseq ajoutent des raccourcis de liaison, d'inclusion et de repliement par-dessus CommonMark.

### Liens wiki, ancres de section et alias

Les liens Markdown classiques demandent des chemins relatifs exacts. Obsidian ajoute les doubles crochets pour lier une note par son nom n'importe où dans le coffre, viser un sous-titre avec `#` et renommer le texte cliquable avec `|`.

**Markdown brut :**

```markdown
Voir [[optimisation-postgres]] pour les réglages d'autovacuum.
Vérifier [[optimisation-postgres#Pool de connexions|taille du pool]] avant de modifier les workers.
```

**Rendu observé :**

- **Dans Obsidian :** Les deux cibles deviennent des liens internes cliquables (`optimisation-postgres` et `taille du pool`) et alimentent automatiquement le panneau des rétroliens (Backlinks) de la note cible.
- **Sur GitHub :** GitHub n'interprète pas les doubles crochets et affiche la syntaxe brute :

> Voir [[optimisation-postgres]] pour les réglages d'autovacuum.
> Vérifier [[optimisation-postgres#Pool de connexions|taille du pool]] avant de modifier les workers.

### Inclusion de notes et de sections (transclusion)

Un point d'exclamation (`!`) placé devant un lien wiki insère le contenu complet d'une note ou d'une section directement dans la page courante.

**Markdown brut :**

```markdown
## Rappels de mise en production

![[checklist-deploiement#Fenêtre de rollback]]
```

**Rendu observé :**

- **Dans Obsidian :** La section `Fenêtre de rollback` du fichier `checklist-deploiement.md` s'affiche intégrée dans un cadre. Toute modification du fichier source met à jour chaque note qui l'inclut.
- **Sur GitHub :** Le marqueur reste affiché tel quel en texte brut :

> ## Rappels de mise en production
>
> ![[checklist-deploiement#Fenêtre de rollback]]

### Étiquettes imbriquées (tags hiérarchiques)

Obsidian et Logseq indexent les chaînes `#tag/sous-sujet` dans le corps du texte comme une arborescence de filtres, là où GitHub les laisse en caractères ordinaires.

**Markdown brut :**

```markdown
Statut : #statut/accepte
Domaine : #architecture/stockage/redis
```

**Rendu observé :**

- **Dans Obsidian :** Construit une hiérarchie cliquable dans la vue Tags (`architecture` -> `stockage` -> `redis`).
- **Sur GitHub :** S'affiche en texte brut :

> Statut : #statut/accepte
> Domaine : #architecture/stockage/redis

Évitez de placer un `#tag` en colonne 1 s'il risque d'être suivi d'un espace, car `# statut` crée un titre de niveau 1 en CommonMark.

### Encarts Obsidian vs alertes GitHub

GitHub et Obsidian s'appuient tous deux sur la syntaxe de citation (`>`). GitHub reconnaît cinq mots-clés fixes (`NOTE`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`). Obsidian accepte des dizaines de types (`info`, `abstract`, `todo`, `bug`), des titres personnalisés et les modificateurs `+` (déplié par défaut) ou `-` (replié par défaut).

**Markdown brut (callout pliable Obsidian vs alerte GFM) :**

```markdown
> [!abstract]- Calendrier de migration (replié dans Obsidian)
> La double écriture démarre le 1er avril et la bascule finale a lieu le 15 avril.

> [!NOTE]
> La double écriture démarre le 1er avril et la bascule finale a lieu le 15 avril.
```

**Rendu sur GitHub :**

> [!abstract]- Calendrier de migration (replié dans Obsidian)
> La double écriture démarre le 1er avril et la bascule finale a lieu le 15 avril.

> [!NOTE]
> La double écriture démarre le 1er avril et la bascule finale a lieu le 15 avril.

GitHub transforme `[!NOTE]` en bannière bleue, tandis que `[!abstract]-` retombe en simple bloc de citation gris qui conserve `[!abstract]-` en texte visible.

---

## 3. Moteurs Docs-as-Code

Les équipes publient leur documentation technique depuis Git avec des outils comme Docusaurus, MkDocs Material, VitePress ou Astro Starlight. Chacun ajoute ses directives de blocs ou composants interactifs au Markdown standard.

### Admonitions par conteneur (`:::` et `!!!`)

Les générateurs JavaScript (Docusaurus, VitePress, Starlight) utilisent des conteneurs entourés de trois deux-points (`:::`). MkDocs Material (basé sur Python-Markdown) utilise trois points d'exclamation (`!!!` pour un encart fixe, `???` pour un encart pliable) avec un corps indenté de 4 espaces.

**Markdown brut (Docusaurus / VitePress) :**

```markdown
:::tip Seuil de production
Conservez `maxmemory-policy` à `volatile-ttl` sur Redis pour éviter d'évincer des clés sans expiration.
:::
```

**Markdown brut (MkDocs Material) :**

```markdown
!!! warning "Délai de bascule"
    La promotion d'un nœud réplica prend entre 3 et 5 secondes lors d'un arrêt du primaire.
```

**Rendu observé :**

- **Dans Docusaurus / MkDocs Material :** Ces deux blocs produisent un encart coloré doté d'une icône et d'un titre en gras, équivalent aux alertes natives `[!TIP]` et `[!WARNING]` de GitHub ci-dessous :

> [!TIP]
> **Seuil de production :** Conservez `maxmemory-policy` à `volatile-ttl` sur Redis pour éviter d'évincer des clés sans expiration.

> [!WARNING]
> **Délai de bascule :** La promotion d'un nœud réplica prend entre 3 et 5 secondes lors d'un arrêt du primaire.

- **Sur GitHub :** GitHub affiche `:::` et `!!!` en clair (et interprète la ligne indentée de 4 espaces de MkDocs comme un bloc de code indenté) :

:::tip Seuil de production
Conservez `maxmemory-policy` à `volatile-ttl` sur Redis pour éviter d'évincer des clés sans expiration.
:::

!!! warning "Délai de bascule"
    La promotion d'un nœud réplica prend entre 3 et 5 secondes lors d'un arrêt du primaire.

### MDX et imports de composants JSX

Docusaurus et Astro Starlight gèrent l'extension `.mdx`, qui mélange instructions `import` JavaScript, composants React/Preact et paragraphes Markdown.

**MDX brut (`install-guide.mdx`) :**

````mdx
---
title: Installation du client
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Installez l'outil en ligne de commande adapté à votre environnement :

<Tabs>
  <TabItem value="cargo" label="Cargo">

```bash
cargo install logpulse
```

  </TabItem>
  <TabItem value="brew" label="Homebrew">

```bash
brew install logpulse-cli/tap/logpulse
```

  </TabItem>
</Tabs>
````

**Rendu observé :**

- **Dans Docusaurus / Starlight :** Génère deux onglets interactifs `Cargo` et `Homebrew` synchronisés sur toute la page.
- **Sur GitHub :** GitHub affiche un fichier `.mdx` comme du code brut ou supprime les balises `<Tabs>` et `<TabItem>` inconnues, tout en laissant la ligne `import Tabs ...` visible en haut du document. Notez aussi les lignes vides autour des blocs de code à l'intérieur de `<TabItem>` : MDX exige ces lignes vides dès que du Markdown apparaît dans une balise JSX.

### Stratégies de portabilité

Multiplier les syntaxes propriétaires dans les documents de référence complique toute migration future entre outils.

| Élément | Socle portable (CommonMark / GFM) | Syntaxe propriétaire | Coût de migration |
| --- | --- | --- | --- |
| Métadonnées | Frontmatter YAML à la ligne 1 (`title`, `date`, `tags`) | Champs inline Dataview ou JSON propriétaire | Faible avec des clés YAML classiques |
| Liens internes | Liens relatifs `[texte](./fichier.md#ancre)` | `[[lien-wiki\|alias]]` | Élevé ; demande un script de réécriture hors Obsidian |
| Encarts | Alertes GFM `[!NOTE]`, `[!TIP]`, `[!WARNING]` | `:::tip`, `!!! note`, `> [!abstract]-` | Moyen ; des plugins remark ou markdown-it traduisent le GFM |
| Blocs interactifs | `<details>` / `<summary>` | Onglets MDX `<Tabs>` et JSX | Élevé ; `.mdx` échoue dans un parseur CommonMark standard |

Trois règles gardent un dépôt portable :

1. Activez l'option **Utiliser les liens Markdown** (au lieu des liens Wiki) dans les réglages d'Obsidian (`Fichiers et liens`) dès qu'un coffre est suivi sous Git.
2. Rédigez les ADR, procédures d'exploitation et spécifications d'API en `.md` standard (GFM + frontmatter YAML), et réservez `.mdx` aux pages vitrines ou guides interactifs d'un portail web.
3. Privilégiez les alertes GFM (`> [!NOTE]`, `> [!WARNING]`) et les blocs `<details>` aux conteneurs `:::` ou `!!!` lorsque les équipes lisent la documentation directement sur GitHub.

---

## 4. Mini-Projet 5 : ADR portable (Architecture Decision Record)

Transformez les notes brutes suivantes en un ADR structuré, valide et portable (`ADR-014`).

### Texte brut de départ

````text
adr 014 - basculer le stockage des sessions de postgres vers redis
date 2026-03-18
auteurs: Nadia Kone, Samir Patel
tags: architecture, redis, sessions
slug: /adr/014-redis-session-store
draft: false
statut: Accepté

contexte:
la table user_sessions dans postgres a atteint 42 000 écritures/sec lors des pics de connexion du matin. la contention sur les verrous de ligne lors de UPDATE expires_at a fait monter la latence p99 de lecture à 140 ms. les réplicas de lecture n'ont pas aidé car chaque requête authentifiée rafraîchit expires_at. voir [[replicas-postgres#Amplification d'écriture|charge d'écriture Postgres]].

décision:
déplacer les jetons de session éphémères (TTL 24h) vers un cluster Redis de 3 nœuds avec persistance AOF (appendfsync everysec). conserver l'historique d'audit long terme et le journal de révocation des refresh tokens dans PostgreSQL. voir [[runbook-failover-redis]] pour la bascule.

compromis comparés:
1) PostgreSQL (existant): latence p99 140 ms, durabilité ACID forte, révocation simple en SQL, coût d'écriture élevé sur le primaire.
2) Cluster Redis: latence p99 1,8 ms, persistance disque à 1s près, expiration par TTL + suppression de clé pour la révocation, ajoute un coût RAM et exploitation cluster (plafond 32 Go, politique volatile-ttl).
3) JWT stateless: latence p99 < 0,5 ms (vérification locale), aucune persistance, révocation immédiate difficile (impose une liste noire de toute façon), coût serveur minimal.

conséquences:
positif: latence p99 tombe de 140 ms à 1,8 ms, baisse de 65 % des IOPS d'écriture sur le primaire postgres.
risques: plafond mémoire de 32 Go impose la politique d'éviction volatile-ttl ; double écriture sur 14 jours requise pendant la bascule.
tags internes: #architecture/stockage #adr/accepte
````

### Liste des exigences

1. Commencez le fichier solution dès la **ligne 1** par un frontmatter YAML valide incluant `title`, `date`, `slug`, `draft`, `authors`, `tags` et `status`.
2. Organisez le document selon la structure ADR standard : résumé de statut, Contexte, Décision, tableau comparatif des compromis (PostgreSQL, Cluster Redis, JWT stateless) et Conséquences (positives et risques).
3. Remplacez les liens wiki Obsidian `[[...]]` et tags `#tag/sous-tag` par une syntaxe portable (ancres de section ou code inline, et champs YAML), et ajoutez une alerte GFM `[!WARNING]` sur la limite mémoire de 32 Go et la politique `volatile-ttl`.
4. Terminez par une courte note comparant le rendu de ces choix entre **GitHub (GFM)**, **Obsidian** et **Docusaurus**.

Comparez votre version avec le corrigé complet dans [./solution_05.md](./solution_05.md).

---

[<< Jour 4](../04_Jour_Mermaid_Maths_Et_HTML/README.md) | [🏠 Accueil](../README.md) | [Jour 6 >>](../06_Jour_Qualite_Slides_Et_Publication/README.md)
