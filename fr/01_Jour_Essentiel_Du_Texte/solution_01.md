[🇬🇧 English](../../01_Day_Text_Essentials/solution_01.md) | **🇫🇷 Français**

[<< Retour à la leçon Jour 1](./README.md) | [🏠 Accueil](../README.md) | [Jour 2 >>](../02_Jour_Listes_Liens_Et_Images/README.md)

---

# Solution Jour 1 : Post-mortem et annonce de CLI Tool v2.0

## Partie 1 : Document rendu

---

# Sortie de CLI Tool v2.0 et post-mortem de l'incident #104

## Résumé de l'incident

Mardi à 14h20 UTC, les déploiements ont bloqué pendant 18 minutes après la publication de la version `1.9.4`.

\#104 a été ouvert lorsque la boucle de reprise a saturé tous les threads disponibles. Aucune donnée client n'a été perdue.

---

## Avertissement de sécurité

> **Action requise avant la mise à jour**
>
> Renouvelez immédiatement votre jeton API projet si vous avez lancé la `v1.9.4` avec `--insecure-skip-verify`. Exécutez `cli-tool auth rotate` avant de passer en `v2.0.0`.
>
> Vérifiez votre configuration locale dans `C:\Users\ops\.cli\config.json` ou `~/.cli/config.json`.

---

## Options v1 obsolètes contre options v2

L'ancienne option ~~`--legacy-token`~~ est supprimée en `v2.0.0`.

L'ancienne option ~~`--verbose-json`~~ est remplacée par `--format json`.

La nouvelle option **`--retry-limit`** vaut `3` par défaut.

---

## Note sur le SDK Python

Les fonctions acceptant \*args et \*\*kwargs transmettent les options à `request_handler(timeout=10)`.

Filtrez les journaux avec \[staging\] ou \[prod\], et ne passez jamais `raw_token` dans la chaîne de requête.

---

## Commandes de vérification et charge utile

Contrôlez la version installée puis lancez un test à blanc :

```bash
cli-tool --version
cli-tool deploy --dry-run --format json
```

Exemple de réponse JSON :

```json
{
  "status": "ok",
  "version": "2.0.0",
  "retries": 3
}
```

Vérification Python :

```python
from cli_tool import Client

client = Client(retry_limit=3)
print(client.health())
```

---

## Partie 2 : Code source Markdown complet

````markdown
# Sortie de CLI Tool v2.0 et post-mortem de l'incident #104

## Résumé de l'incident

Mardi à 14h20 UTC, les déploiements ont bloqué pendant 18 minutes après la publication de la version `1.9.4`.

\#104 a été ouvert lorsque la boucle de reprise a saturé tous les threads disponibles. Aucune donnée client n'a été perdue.

---

## Avertissement de sécurité

> **Action requise avant la mise à jour**
>
> Renouvelez immédiatement votre jeton API projet si vous avez lancé la `v1.9.4` avec `--insecure-skip-verify`. Exécutez `cli-tool auth rotate` avant de passer en `v2.0.0`.
>
> Vérifiez votre configuration locale dans `C:\Users\ops\.cli\config.json` ou `~/.cli/config.json`.

---

## Options v1 obsolètes contre options v2

L'ancienne option ~~`--legacy-token`~~ est supprimée en `v2.0.0`.

L'ancienne option ~~`--verbose-json`~~ est remplacée par `--format json`.

La nouvelle option **`--retry-limit`** vaut `3` par défaut.

---

## Note sur le SDK Python

Les fonctions acceptant \*args et \*\*kwargs transmettent les options à `request_handler(timeout=10)`.

Filtrez les journaux avec \[staging\] ou \[prod\], et ne passez jamais `raw_token` dans la chaîne de requête.

---

## Commandes de vérification et charge utile

Contrôlez la version installée puis lancez un test à blanc :

```bash
cli-tool --version
cli-tool deploy --dry-run --format json
```

Exemple de réponse JSON :

```json
{
  "status": "ok",
  "version": "2.0.0",
  "retries": 3
}
```

Vérification Python :

```python
from cli_tool import Client

client = Client(retry_limit=3)
print(client.health())
```
````

## Partie 3 : Points techniques à retenir

- Échapper `#104` avec `\` en début de ligne empêche l'analyseur d'interpréter le numéro de ticket comme un titre de niveau 1. Dans le titre du document, `#104` arrive après d'autres mots et ne déclenche donc pas la règle ATX.
- Échapper `\*args`, `\*\*kwargs` et `\[staging\]` évite que deux astérisques ou crochets sur une même ligne créent un italique involontaire ou un lien cassé, tout en gardant une typographie de texte courant.
- Placer `>` sur les lignes vides intermédiaires maintient tout l'avertissement de sécurité dans un seul encadré. Encadrer `C:\Users\ops\.cli\config.json` avec des accents graves conserve chaque barre oblique inversée intacte pour le copier-coller sans avoir à doubler les antislashs.
- Laisser une ligne vide avant chaque `---` écarte le piège Setext et garantit des séparateurs horizontaux nets entre les sections `##`.
- Étiqueter les blocs avec `bash`, `json` et `python` active la coloration syntaxique et facilite la validation automatisée des extraits en intégration continue. L'encapsulage du source complet par quatre accents graves (` ````markdown `) évite que les blocs internes à trois accents graves ferment le bloc principal prématurément.

---

[<< Retour à la leçon Jour 1](./README.md) | [🏠 Accueil](../README.md) | [Jour 2 >>](../02_Jour_Listes_Liens_Et_Images/README.md)
