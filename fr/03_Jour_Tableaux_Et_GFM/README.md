[🇬🇧 English](../../03_Day_Tables_And_GFM/README.md) | **🇫🇷 Français**

[<< Jour 2](../02_Jour_Listes_Liens_Et_Images/README.md) | [🏠 Accueil](../README.md) | [Jour 4 >>](../04_Jour_Mermaid_Maths_Et_HTML/README.md)

# Jour 3 : Tableaux et GitHub Flavored Markdown (GFM)

**Durée estimée :** ~40 min

CommonMark de base couvre les paragraphes, les titres, les listes, les liens et les blocs de code, sans prévoir les tableaux de données, les bandeaux d'alerte, les sections repliables, les notes de bas de page ni les références de dépôt. GitHub Flavored Markdown (GFM) et le moteur de rendu GitHub ajoutent ces blocs tout en gardant un fichier texte lisible dans un éditeur.

## Objectifs d'apprentissage

- Construire des tableaux avec alignement des colonnes, formatage en ligne, échappement des barres verticales et sauts de ligne `<br>`.
- Choisir entre les cinq types d'alertes officiels GitHub sans surcharger la page.
- Masquer les journaux longs dans des blocs `<details>` compatibles avec le rendu Markdown.
- Rédiger des notes de bas de page nommées et multi-lignes pour documenter des mesures ou des sources.
- Formater des correctifs de configuration avec des blocs `diff`, des codes courts d'emoji et des liens automatiques GitHub sûrs.

## Tableaux en Markdown

Un tableau GFM demande une ligne d'en-tête, une ligne de séparation composée de tirets et zéro ou plusieurs lignes de données. Chaque cellule est séparée par une barre verticale (`|`). Les barres extérieures au début et à la fin de chaque ligne restent facultatives dans la spécification GFM, mais les conserver évite les erreurs de découpage quand une ligne commence par une mise en forme ou une cellule vide.

**Markdown brut :**

```markdown
| Méthode | Point d'accès | Rôle |
| --- | --- | --- |
| GET | /v3/accounts | Lister les comptes de l'espace |
| POST | /v3/tokens | Générer un jeton d'accès |
```

**Rendu :**

| Méthode | Point d'accès | Rôle |
| --- | --- | --- |
| GET | /v3/accounts | Lister les comptes de l'espace |
| POST | /v3/tokens | Générer un jeton d'accès |

### Alignement des colonnes et mise en forme

Ajoutez deux points (`:`) sur la ligne de séparation pour aligner une colonne : `:---` aligne à gauche (comportement par défaut), `:---:` centre le contenu et `---:` aligne à droite. L'alignement à droite facilite la comparaison verticale des nombres et des latences.

Une cellule accepte le code en ligne, le gras, l'italique et les liens. Les éléments de bloc comme les titres, les listes et les blocs de code délimités ne fonctionnent pas dans un tableau GFM.

**Markdown brut :**

```markdown
| Service | Niveau | Latence (ms) | Documentation |
| :--- | :---: | ---: | :--- |
| **auth-api** | `core` | 41 | [Spec](https://github.github.com/gfm/) |
| **export-worker** | `async` | 310 | *Interne* |
```

**Rendu :**

| Service | Niveau | Latence (ms) | Documentation |
| :--- | :---: | ---: | :--- |
| **auth-api** | `core` | 41 | [Spec](https://github.github.com/gfm/) |
| **export-worker** | `async` | 310 | *Interne* |

### Échapper les barres verticales et insérer des sauts de ligne

GFM découpe les cellules sur `|` avant même d'analyser les backticks du code en ligne. Si vous écrivez `` `a | b` `` sans échappement dans une cellule, l'analyseur scinde la cellule en deux colonnes. Échappez chaque barre verticale littérale avec un antislash (`\|`), y compris à l'intérieur des backticks.

Comme un retour à la ligne termine la ligne du tableau, utilisez la balise HTML `<br>` pour afficher plusieurs lignes dans une même cellule.

**Markdown brut :**

```markdown
| Paramètre | Syntaxe acceptée | Remarques |
| :--- | :--- | :--- |
| `filter` | `role:admin\|owner` | Barre échappée dans du code en ligne |
| `sort` | `created_at:desc` | Première ligne.<br>Deuxième ligne après `<br>`. |
```

**Rendu :**

| Paramètre | Syntaxe acceptée | Remarques |
| :--- | :--- | :--- |
| `filter` | `role:admin\|owner` | Barre échappée dans du code en ligne |
| `sort` | `created_at:desc` | Première ligne.<br>Deuxième ligne après `<br>`. |

### Source alignée ou source compacte

Ajoutez des espaces pour aligner visuellement les colonnes dans les petits tableaux stables, ce qui améliore la lecture directe du fichier `.md`. Dans les tableaux modifiés souvent, évitez le rembourrage d'espaces : l'ajout d'une valeur longue obligerait à modifier les espaces de toutes les lignes et polluerait chaque `git diff`.

**Markdown brut (format compact pour des diffs Git propres) :**

```markdown
| Option | Défaut | Description |
| --- | --- | --- |
| --strict | false | Échouer la compilation au moindre avertissement |
| --max-concurrency | 16 | Nombre maximal de threads parallèles |
```

**Rendu :**

| Option | Défaut | Description |
| --- | --- | --- |
| --strict | false | Échouer la compilation au moindre avertissement |
| --max-concurrency | 16 | Nombre maximal de threads parallèles |

## Alertes GitHub

GitHub transforme certains blocs de citation en bandeaux colorés. Placez la balise en majuscules sur la première ligne (`> [!TYPE]`), puis rédigez le contenu sur les lignes `>` suivantes.

**Markdown brut :**

```markdown
> [!NOTE]
> Information contextuelle utile même lors d'une lecture rapide.

> [!TIP]
> Astuce ou raccourci de configuration facultatif qui fait gagner du temps.

> [!IMPORTANT]
> Prérequis indispensable que le lecteur doit respecter pour réussir la procédure.

> [!WARNING]
> Avertissement urgent sur un changement rétro-incompatible, une dépréciation ou une coupure.

> [!CAUTION]
> Action à haut risque pouvant entraîner une perte de données ou une exposition de sécurité.
```

**Rendu :**

> [!NOTE]
> Information contextuelle utile même lors d'une lecture rapide.

> [!TIP]
> Astuce ou raccourci de configuration facultatif qui fait gagner du temps.

> [!IMPORTANT]
> Prérequis indispensable que le lecteur doit respecter pour réussir la procédure.

> [!WARNING]
> Avertissement urgent sur un changement rétro-incompatible, une dépréciation ou une coupure.

> [!CAUTION]
> Action à haut risque pouvant entraîner une perte de données ou une exposition de sécurité.

Dosez les alertes avec retenue. Empiler quatre ou cinq bandeaux dans une même section banalise l'avertissement et empêche le lecteur de repérer le vrai danger.

## Sections repliables (`<details>`)

Les traces d'erreur, les réponses JSON complètes et les journaux verbeux encombrent un guide technique lorsqu'ils restent affichés en permanence. Placez-les dans `<details>` avec un titre `<summary>` pour laisser le lecteur déplier les détails uniquement en cas de diagnostic.

Deux lignes vides sont obligatoires dès que le contenu interne utilise du Markdown (listes, tableaux ou blocs de code) :

1. Laissez une ligne vide immédiatement après `</summary>`.
2. Laissez une ligne vide immédiatement avant `</details>`.

Sans la ligne vide après `</summary>`, CommonMark continue d'interpréter le bloc comme du HTML brut et affiche les triples backticks ou les tirets de liste tels quels.

**Markdown brut :**

````markdown
<details>
<summary>Afficher un exemple de réponse HTTP 401</summary>

```json
{
  "error": "invalid_auth_header",
  "status": 401,
  "hint": "Replace X-API-Key with Authorization: Bearer <token>"
}
```

</details>
````

**Rendu :**

<details>
<summary>Afficher un exemple de réponse HTTP 401</summary>

```json
{
  "error": "invalid_auth_header",
  "status": 401,
  "hint": "Replace X-API-Key with Authorization: Bearer <token>"
}
```

</details>

Ajoutez l'attribut `open` (`<details open>`) lorsque la section doit apparaître ouverte par défaut au chargement, par exemple pour une liste de vérification préalable.

**Markdown brut :**

```markdown
<details open>
<summary>Vérifications avant bascule</summary>

- Confirmer que la sauvegarde de la base date de moins de 15 minutes.
- Vérifier que les tests de fumée passent sur la branche de livraison.

</details>
```

**Rendu :**

<details open>
<summary>Vérifications avant bascule</summary>

- Confirmer que la sauvegarde de la base date de moins de 15 minutes.
- Vérifier que les tests de fumée passent sur la branche de livraison.

</details>

## Notes de bas de page

Les notes de bas de page déportent les paramètres matériels, les sources et les remarques annexes hors du flux principal. Placez un marqueur `[^id]` dans le texte et définissez `[^id]:` ailleurs dans le document. Les identifiants nommés comme `[^gfm-hw]` évitent de renuméroter manuellement toute la suite lorsque vous ajoutez une note plus haut dans le fichier.

Indentez de quatre espaces tout paragraphe supplémentaire appartenant à la même note de bas de page.

**Markdown brut :**

```markdown
La latence médiane a diminué de 56 % sous charge constante[^gfm-hw].

[^gfm-hw]: Mesuré sur des instances `c6i.2xlarge` dans `us-east-1` pendant 5 minutes.

    La terminaison TLS 1.3 était assurée par le répartiteur de charge avec keep-alive actif.
```

**Rendu :**

La latence médiane a diminué de 56 % sous charge constante[^gfm-hw].

[^gfm-hw]: Mesuré sur des instances `c6i.2xlarge` dans `us-east-1` pendant 5 minutes.

    La terminaison TLS 1.3 était assurée par le répartiteur de charge avec keep-alive actif.

GitHub regroupe automatiquement toutes les définitions de notes en bas de la page, quel que soit leur emplacement dans le fichier source. Cliquer sur l'exposant ci-dessus fait défiler la page vers la note finale, et cliquer sur la flèche de retour ramène au paragraphe.

## Blocs diff, codes courts d'emoji et liens automatiques GitHub

### Blocs diff

L'identifiant de langage `diff` colore les ajouts et suppressions dans les correctifs de configuration et les guides de migration. En colonne 1, `-` colore la ligne en rouge, `+` la colore en vert, `@@ ... @@` affiche l'en-tête de plage et `!` marque une ligne modifiée en style diff contextuel. Ne placez jamais d'espace avant `+` ou `-`, sinon le parseur les traite comme du contexte inchangé.

**Markdown brut :**

````markdown
```diff
@@ -1,4 +1,5 @@
 server:
-  port: 8080
-  auth_header: X-API-Key
+  port: 8443
+  auth_scheme: Bearer
+  tls_min_version: "1.3"
```
````

**Rendu :**

```diff
@@ -1,4 +1,5 @@
 server:
-  port: 8080
-  auth_header: X-API-Key
+  port: 8443
+  auth_scheme: Bearer
+  tls_min_version: "1.3"
```

### Codes courts d'emoji

GitHub convertit les codes courts entourés de deux points dans les fichiers, tickets et pull requests. Réservez des indicateurs clairs comme `:white_check_mark:`, `:warning:` et `:rocket:` aux tableaux d'état ou aux listes de contrôle, sans en décorer les titres de section.

**Markdown brut :**

```markdown
- :white_check_mark: Validation du schéma réussie
- :warning: Ancien point d'accès déprécié le 2026-06-30
- :rocket: Version candidate étiquetée
```

**Rendu :**

- :white_check_mark: Validation du schéma réussie
- :warning: Ancien point d'accès déprécié le 2026-06-30
- :rocket: Version candidate étiquetée

Les parseurs CommonMark hors GitHub ne remplacent pas `:shortcode:`, donc utilisez directement des caractères UTF-8 si la documentation vise un générateur statique comme Hugo ou MkDocs sans extension dédiée.

### Liens automatiques et références GitHub

GFM transforme automatiquement les URL `https://` brutes et les adresses e-mail en liens cliquables. Sur GitHub, les numéros de tickets, les mentions d'utilisateurs et les empreintes SHA de commit deviennent aussi des liens vers les objets du dépôt. Gardez vos exemples de syntaxe dans des blocs de code ou échappés dans vos leçons pour éviter de créer de faux liens locaux ou de notifier de vrais comptes GitHub.

**Markdown brut (URL automatique vs syntaxe de référence protégée en code) :**

```markdown
Lien automatique GFM : https://commonmark.org

Références GitHub (actives dans les tickets, PR et docs du dépôt) :
- Ticket ou PR : `#123` ou `owner/repo#123`
- Mention d'utilisateur : `@octocat`
- Empreinte SHA de commit (7+ caractères hex) : `9fceb02` ou `owner/repo@9fceb02`
```

**Rendu :**

Lien automatique GFM : https://commonmark.org

Références GitHub (actives dans les tickets, PR et docs du dépôt) :
- Ticket ou PR : `#123` ou `owner/repo#123`
- Mention d'utilisateur : `@octocat`
- Empreinte SHA de commit (7+ caractères hex) : `9fceb02` ou `owner/repo@9fceb02`

## Mini-projet 3 : Notes de migration API v2 -> v3 et benchmarks

Transformez le texte brut ci-dessous en une note de version structurée avec les outils du Jour 3.

````text
Notes de migration API v2 -> v3 et benchmarks
Dernière mise à jour : 2026-04-15

RUPTURE DE COMPATIBILITÉ : À partir du 2026-07-01, l'API v2 refuse l'en-tête X-API-Key et renvoie HTTP 401. Tous les clients en production doivent passer à Authorization: Bearer <token> avant le 2026-06-30.

Astuce : Activez un backoff exponentiel sur les réponses 429 et 503 avant de basculer le trafic afin d'absorber les pics transitoires sans perdre de requêtes.

Correspondance des points d'accès et comparatif de latence :
- GET /v2/users -> GET /v3/accounts | Statut : Prêt | Ancien p95 : 142 ms | Nouveau p95 : 68 ms | Notes : Syntaxe de filtre avec barre OU comme ?filter=role:admin|owner
- POST /v2/sessions -> POST /v3/tokens | Statut : Prêt | Ancien p95 : 95 ms | Nouveau p95 : 41 ms | Notes : Retourne un JWT courte durée + jeton de rafraîchissement
- GET /v2/reports/export -> POST /v3/exports | Statut : v2 dépréciée | Ancien p95 : 1840 ms | Nouveau p95 : 310 ms | Notes : Retourne HTTP 202 Accepted ; interroger l'en-tête Location pour récupérer l'URL du fichier

Détails matériels pour la note de bas de page : Benchmarks exécutés sur des instances c6i.2xlarge (8 vCPU, 16 GiB RAM, us-east-1) avec wrk2 à 500 connexions simultanées pendant 5 minutes. La terminaison TLS 1.3 en périphérie est restée active pour les tests v2 et v3.

Correctif de configuration client :
Supprimer base_url: https://api.example.com/v2 et auth_header: X-API-Key, passer timeout_ms de 5000 à 2500, et ajouter base_url: https://api.example.com/v3, auth_scheme: Bearer et retry_backoff: exponential.

Exemple de trace d'erreur v2 (à replier) :
HTTP/1.1 401 Unauthorized
Date: Wed, 01 Jul 2026 00:00:04 GMT
Content-Type: application/json
X-Request-Id: req_94f18c2e

{
  "error": "legacy_auth_removed",
  "message": "X-API-Key is no longer accepted after 2026-06-30",
  "docs_url": "https://api.example.com/docs/v3/auth"
}
````

### Liste des exigences

- [ ] Ajouter une alerte `> [!CAUTION]` (ou `> [!WARNING]`) pour la coupure de `X-API-Key` et une alerte `> [!TIP]` pour le backoff exponentiel.
- [ ] Construire un tableau avec les chemins alignés à gauche, le statut centré (`:white_check_mark:` / `:warning:`), les latences p95 alignées à droite (`---:`), l'échappement de la barre verticale (`\|`) et des sauts de ligne `<br>` quand c'est utile.
- [ ] Attacher une note de bas de page nommée multi-lignes (`[^bench]`) pour documenter les instances `c6i.2xlarge` et TLS 1.3.
- [ ] Présenter la mise à jour de configuration dans un bloc ` ```diff `.
- [ ] Placer la trace HTTP 401 dans un bloc `<details>` fermé par défaut, avec les lignes vides obligatoires après `</summary>` et avant `</details>`.

Comparez votre résultat avec la solution de référence : [./solution_03.md](./solution_03.md).

---

[<< Jour 2](../02_Jour_Listes_Liens_Et_Images/README.md) | [🏠 Accueil](../README.md) | [Jour 4 >>](../04_Jour_Mermaid_Maths_Et_HTML/README.md)
