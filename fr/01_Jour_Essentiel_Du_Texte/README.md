[🇬🇧 English](../../01_Day_Text_Essentials/README.md) | **🇫🇷 Français**

[🏠 Accueil](../README.md) | [Jour 2 >>](../02_Jour_Listes_Liens_Et_Images/README.md)

---

# Jour 1 : L'essentiel du texte et les blocs de code

Temps estimé : ~35 min

À l'issue de cette leçon, vous saurez :

- Structurer un document avec des titres ATX valides sans sauter de niveau hiérarchique.
- Gérer les paragraphes et les sauts de ligne forcés sans casser la lecture sur petit écran.
- Appliquer l'emphase, les citations multi-paragraphes et les séparateurs horizontaux en évitant le piège des titres Setext.
- Écrire du code en ligne, des blocs de code colorés par langage, des blocs imbriqués et des caractères échappés.

---

## 1. Titres

Markdown propose six niveaux de titres, notés avec un à six `#` suivis d'une espace obligatoire (syntaxe ATX). Sans espace après le croisillon, `#Titre` reste du texte brut dans CommonMark comme dans GitHub Flavored Markdown (GFM).

Utilisez un seul titre `#` pour le titre principal du document, puis descendez niveau par niveau (`##`, ensuite `###`). Passer directement de `##` à `####` pour réduire la taille de police perturbe les lecteurs d'écran et les sommaires générés automatiquement.

Source Markdown :

```markdown
# Exemple H1 : Titre du projet
## Exemple H2 : Architecture
### Exemple H3 : Moteur de stockage
#### Exemple H4 : Couche de cache
##### Exemple H5 : Politique d'éviction
###### Exemple H6 : Note interne
```

Rendu :

# Exemple H1 : Titre du projet
## Exemple H2 : Architecture
### Exemple H3 : Moteur de stockage
#### Exemple H4 : Couche de cache
##### Exemple H5 : Politique d'éviction
###### Exemple H6 : Note interne

### Syntaxe ATX contre syntaxe Setext

Une syntaxe plus ancienne, dite Setext, utilise `===` sur la ligne suivante pour H1 et `---` pour H2. Les équipes techniques préfèrent la syntaxe ATX parce que Setext s'arrête au niveau 2, oblige à ajuster la longueur des soulignements à chaque modification de titre et provoque des erreurs lorsqu'un séparateur `---` touche un paragraphe.

Source Markdown :

```markdown
Titre Setext de niveau 1
========================

Titre Setext de niveau 2
------------------------
```

Rendu :

Titre Setext de niveau 1
========================

Titre Setext de niveau 2
------------------------

## 2. Paragraphes et retours à la ligne

Une ligne vide sépare deux paragraphes. Un simple retour à la ligne dans le fichier source produit un saut de ligne souple, que l'analyseur remplace par une espace ordinaire au rendu.

Pour forcer un retour à la ligne dans un même bloc (pour une adresse postale ou des métadonnées courtes), placez une barre oblique inversée `\` en fin de ligne, ajoutez deux espaces finales, ou insérez `<br>`. La barre oblique inversée `\` reste la plus lisible dans les diffs Git et résiste aux éditeurs qui suppriment les espaces en fin de ligne à l'enregistrement.

Source Markdown :

```markdown
La première ligne du paragraphe
continue sur la même ligne après rendu.

Le deuxième paragraphe démarre après une ligne vide.

42 rue des Archives\
75004 Paris\
France

Ligne avec balise HTML<br>suivie d'un passage à la ligne.
```

Rendu :

La première ligne du paragraphe
continue sur la même ligne après rendu.

Le deuxième paragraphe démarre après une ligne vide.

42 rue des Archives\
75004 Paris\
France

Ligne avec balise HTML<br>suivie d'un passage à la ligne.

Évitez de couper vos phrases à 80 colonnes avec des sauts forcés dans le texte courant. Ces coupures restent figées sur téléphone ou fenêtre étroite et créent des demi-lignes hachées.

## 3. Emphase et mise en forme du texte

Markdown utilise `*` ou `_` pour l'italique, `**` ou `__` pour le gras, et `***` pour les deux combinés. GitHub Flavored Markdown ajoute `~~` pour le texte barré.

CommonMark applique une règle stricte à l'intérieur d'un mot : les astérisques fonctionnent au milieu d'un mot (`in*croy*able`), alors que les tirets bas restent littéraux pour éviter de mettre en italique une partie d'un identifiant comme `nb_essais_max`. Choisir `*` et `**` par défaut évite ces écarts de comportement.

Source Markdown :

```markdown
*italique avec astérisques* ou _italique avec tirets bas_

**texte en gras** ou __gras avec tirets bas__

***gras et italique*** ou **_marqueurs mixtes_**

~~option obsolète~~

Comportement intramot : in*croy*able contre nb_essais_max
```

Rendu :

*italique avec astérisques* ou _italique avec tirets bas_

**texte en gras** ou __gras avec tirets bas__

***gras et italique*** ou **_marqueurs mixtes_**

~~option obsolète~~

Comportement intramot : in*croy*able contre nb_essais_max

## 4. Citations

Préfixez une ligne avec `>` pour citer une source ou signaler un avertissement de sécurité.

Pour une citation sur plusieurs paragraphes, placez un `>` seul sur la ligne vide qui les sépare. Une ligne totalement vide coupe la citation en deux encadrés distincts. Vous pouvez aussi imbriquer des citations avec `>>` et placer des titres, du gras et du code en ligne à l'intérieur.

Source Markdown :

```markdown
> Citation d'un seul paragraphe résumant un choix d'architecture.

> ### Avis de sécurité
>
> Renouvelez votre **jeton d'API** avant d'exécuter `cli-tool init`.
>
> > Citation imbriquée issue du bulletin de sécurité amont.
```

Rendu :

> Citation d'un seul paragraphe résumant un choix d'architecture.

> ### Avis de sécurité
>
> Renouvelez votre **jeton d'API** avant d'exécuter `cli-tool init`.
>
> > Citation imbriquée issue du bulletin de sécurité amont.

Observez la différence lorsqu'on omet `>` sur la ligne intermédiaire :

Source Markdown :

```markdown
> Premier paragraphe de la citation.

> Deuxième paragraphe séparé dans un autre bloc.
```

Rendu :

> Premier paragraphe de la citation.

> Deuxième paragraphe séparé dans un autre bloc.

## 5. Séparateurs horizontaux et piège Setext

Trois tirets (`---`), trois astérisques (`***`) ou trois tirets bas (`___`) seuls sur une ligne affichent une règle horizontale. Adoptez `---` partout dans un même dépôt pour garder des diffs homogènes.

Laissez toujours une ligne vide au-dessus de `---`. Sans cette ligne vide, `---` transforme la ligne précédente en titre H2 (syntaxe Setext) au lieu de tracer un séparateur.

Source Markdown :

```markdown
Un texte avant un séparateur exige une ligne vide.

---

Rapport d'état
---
```

Rendu :

Un texte avant un séparateur exige une ligne vide.

---

Rapport d'état
---

Le texte `Rapport d'état` s'est transformé en grand titre H2. Une seule ligne vide avant `---` suffit à rétablir le comportement attendu.

## 6. Code : extraits en ligne et blocs délimités

### Code en ligne

Encadrez commandes, noms de variables et chemins de fichiers avec des accents graves simples (`` ` ``). Si le code contient lui-même un accent grave littéral, utilisez des accents graves doubles (`` `` ``) avec une espace de part et d'autre (CommonMark retire automatiquement une espace de début et une de fin).

Source Markdown :

```markdown
Exécutez `git status` avant de valider `config.json`.

Afficher un accent grave seul : `` ` ``

Afficher une syntaxe Markdown brute : `` `npm test` ``
```

Rendu :

Exécutez `git status` avant de valider `config.json`.

Afficher un accent grave seul : `` ` ``

Afficher une syntaxe Markdown brute : `` `npm test` ``

### Blocs de code délimités

Entourez les extraits multilignes avec trois accents graves (` ``` `). Indiquer le nom du langage juste après les trois premiers accents graves active la coloration syntaxique et permet aux vérificateurs d'identifier le contenu. Les tildes (`~~~`) fonctionnent de la même manière.

Source Markdown :

````markdown
```bash
export APP_ENV="production"
./bin/migrate --dry-run
```

```python
def delai_nouvel_essai(tentative: int) -> float:
    return min(30.0, 0.5 * (2 ** tentative))
```

```json
{
  "service": "api-facturation",
  "delaiMs": 2500,
  "tentatives": 3
}
```

```sql
SELECT id, statut, date_creation
FROM deploiements
WHERE statut = 'echec'
ORDER BY date_creation DESC;
```
````

Rendu :

```bash
export APP_ENV="production"
./bin/migrate --dry-run
```

```python
def delai_nouvel_essai(tentative: int) -> float:
    return min(30.0, 0.5 * (2 ** tentative))
```

```json
{
  "service": "api-facturation",
  "delaiMs": 2500,
  "tentatives": 3
}
```

```sql
SELECT id, statut, date_creation
FROM deploiements
WHERE statut = 'echec'
ORDER BY date_creation DESC;
```

### Imbriquer des blocs de code

Pour documenter du Markdown contenant lui-même des blocs de code, trois accents graves fermeraient le bloc parent trop tôt. Utilisez quatre accents graves (` ```` `) pour le bloc externe, ou cinq (` ````` `) s'il englobe déjà un bloc à quatre accents graves.

Source Markdown :

`````markdown
````markdown
```bash
pytest -q
```
````
`````

Rendu :

````markdown
```bash
pytest -q
```
````

## 7. Échapper les caractères spéciaux

Placez une barre oblique inversée `\` devant un signe de ponctuation ASCII pour afficher ce caractère tel quel au lieu d'activer une règle Markdown. C'est indispensable lorsqu'une ligne débute par `#104` ou `1.`, ou quand un paragraphe mentionne `*args` et `**kwargs` en Python, car deux astérisques dans la même phrase mettraient les mots intermédiaires en italique.

Dans un extrait de code en ligne ou un bloc délimité, la barre oblique inversée reste littérale et n'échappe rien.

Source Markdown :

```markdown
\#104 a provoqué la saturation des workers de reprise.

Transmettez les paramètres via \*args et \*\*kwargs.

Affichez des crochets littéraux \[staging\] ou un chemin Windows C:\\logs\\app.log.

Afficher des accents graves hors bloc de code : \`pas du code\`.

Dans un extrait de code, l'antislash reste littéral : `\*args`
```

Rendu :

\#104 a provoqué la saturation des workers de reprise.

Transmettez les paramètres via \*args et \*\*kwargs.

Affichez des crochets littéraux \[staging\] ou un chemin Windows C:\\logs\\app.log.

Afficher des accents graves hors bloc de code : \`pas du code\`.

Dans un extrait de code, l'antislash reste littéral : `\*args`

## 8. Mini-projet 1 : Post-mortem et annonce de sortie CLI Tool v2.0

Un ingénieur d'astreinte a collé ces notes brutes dans un canal d'équipe. Mettez-les en forme pour obtenir une note de version GitHub lisible et structurée.

````text
Sortie de CLI Tool v2.0 et post-mortem de l'incident #104

Résumé de l'incident
Mardi à 14h20 UTC, les déploiements ont bloqué pendant 18 minutes après la publication de la version 1.9.4.
#104 a été ouvert lorsque la boucle de reprise a saturé tous les threads disponibles.
Aucune donnée client n'a été perdue.

Avertissement de sécurité
Renouvelez immédiatement votre jeton API projet si vous avez lancé la v1.9.4 avec --insecure-skip-verify.
Exécutez cli-tool auth rotate avant de mettre à jour.
Vérifiez votre configuration locale dans C:\Users\ops\.cli\config.json ou ~/.cli/config.json.

Options v1 obsolètes contre options v2
L'ancienne option --legacy-token est supprimée (retirée en v2.0).
L'ancienne option --verbose-json est remplacée par --format json.
La nouvelle option --retry-limit vaut 3 par défaut.

Note sur le SDK Python
Les fonctions acceptant *args et **kwargs transmettent les options à request_handler(timeout=10).
Filtrez les journaux avec [staging] ou [prod], et ne passez jamais raw_token dans la chaîne de requête.

Commandes de vérification et charge utile
Contrôlez la version installée puis lancez un test à blanc :
cli-tool --version
cli-tool deploy --dry-run --format json

Exemple de réponse JSON :
{"status": "ok", "version": "2.0.0", "retries": 3}

Vérification Python :
from cli_tool import Client
client = Client(retry_limit=3)
print(client.health())
````

### Cahier des charges

- [ ] Utiliser un seul titre `#` pour le titre principal et des titres `##` pour les sections sans sauter de niveau.
- [ ] Mettre l'avertissement de sécurité dans une seule citation multi-paragraphes (`>`) avec du gras et du code en ligne pour les commandes et les chemins.
- [ ] Barrer les options v1 supprimées ou remplacées (`~~...~~`) et mettre en valeur les options v2 avec du code en ligne.
- [ ] Placer les commandes shell, la réponse JSON et le script Python dans des blocs délimités avec les étiquettes `bash`, `json` et `python`.
- [ ] Échapper `#104` en début de ligne, `*args` et `**kwargs` dans le texte, ainsi que les crochets autour de `[staging]` et `[prod]`.
- [ ] Séparer les grandes sections avec `---` précédé d'une ligne vide pour éviter le piège des titres Setext.

Comparez votre résultat avec la solution commentée dans [./solution_01.md](./solution_01.md).

---

[🏠 Accueil](../README.md) | [Jour 2 >>](../02_Jour_Listes_Liens_Et_Images/README.md)
