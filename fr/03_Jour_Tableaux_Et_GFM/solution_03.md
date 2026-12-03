[🇬🇧 English](../../03_Day_Tables_And_GFM/solution_03.md) | **🇫🇷 Français**

[<< Retour à la leçon Jour 3](./README.md) | [🏠 Accueil](../README.md) | [Jour 4 >>](../04_Jour_Mermaid_Maths_Et_HTML/README.md)

# Solution 03 : Notes de migration API v2 -> v3 et benchmarks

## Partie 1 : Document final rendu

### Notes de migration API v2 -> v3 et benchmarks

**Dernière mise à jour :** 2026-04-15

> [!CAUTION]
> À partir du **2026-07-01**, l'API v2 rejette l'en-tête `X-API-Key` avec une réponse `HTTP 401 Unauthorized`. Tous les clients en production doivent passer à `Authorization: Bearer <token>` avant le **2026-06-30**.

> [!TIP]
> Activez un backoff exponentiel sur les réponses `429` et `503` avant de basculer le trafic afin d'absorber les pics transitoires sans perdre de requêtes.

#### Correspondance des points d'accès et latence p95

Comparatif des chemins, du statut de migration et de la latence p95 mesurée entre v2 et v3[^bench] :

| Point d'accès v2 | Point d'accès v3 | Statut | p95 v2 (ms) | p95 v3 (ms) | Notes de migration |
| :--- | :--- | :---: | ---: | ---: | :--- |
| `GET /v2/users` | `GET /v3/accounts` | :white_check_mark: Prêt | 142 | 68 | Filtre OU avec barre verticale :<br>`?filter=role:admin\|owner` |
| `POST /v2/sessions` | `POST /v3/tokens` | :white_check_mark: Prêt | 95 | 41 | Retourne un JWT courte durée<br>et un jeton de rafraîchissement |
| `GET /v2/reports/export` | `POST /v3/exports` | :warning: v2 dépréciée | 1840 | 310 | Retourne `202 Accepted` ;<br>interroger `Location` pour le fichier |

[^bench]: Mesuré avec `wrk2` sur des instances `c6i.2xlarge` (`8 vCPU`, `16 GiB RAM`, `us-east-1`) avec 500 connexions simultanées pendant 5 minutes.

    La terminaison TLS 1.3 en périphérie est restée active pendant les mesures v2 et v3.

#### Correctif de configuration client

Mettez à jour les paramètres d'environnement client vers la v3 et changez le schéma d'authentification :

```diff
@@ -1,4 +1,5 @@
-base_url: https://api.example.com/v2
-auth_header: X-API-Key
-timeout_ms: 5000
+base_url: https://api.example.com/v3
+auth_scheme: Bearer
+timeout_ms: 2500
+retry_backoff: exponential
```

#### Diagnostic

<details>
<summary>Exemple de réponse HTTP 401 d'un client v2 non migré</summary>

```http
HTTP/1.1 401 Unauthorized
Date: Wed, 01 Jul 2026 00:00:04 GMT
Content-Type: application/json
X-Request-Id: req_94f18c2e

{
  "error": "legacy_auth_removed",
  "message": "X-API-Key is no longer accepted after 2026-06-30",
  "docs_url": "https://api.example.com/docs/v3/auth"
}
```

</details>

## Partie 2 : Code source Markdown complet

````markdown
# Notes de migration API v2 -> v3 et benchmarks

**Dernière mise à jour :** 2026-04-15

> [!CAUTION]
> À partir du **2026-07-01**, l'API v2 rejette l'en-tête `X-API-Key` avec une réponse `HTTP 401 Unauthorized`. Tous les clients en production doivent passer à `Authorization: Bearer <token>` avant le **2026-06-30**.

> [!TIP]
> Activez un backoff exponentiel sur les réponses `429` et `503` avant de basculer le trafic afin d'absorber les pics transitoires sans perdre de requêtes.

## Correspondance des points d'accès et latence p95

Comparatif des chemins, du statut de migration et de la latence p95 mesurée entre v2 et v3[^bench] :

| Point d'accès v2 | Point d'accès v3 | Statut | p95 v2 (ms) | p95 v3 (ms) | Notes de migration |
| :--- | :--- | :---: | ---: | ---: | :--- |
| `GET /v2/users` | `GET /v3/accounts` | :white_check_mark: Prêt | 142 | 68 | Filtre OU avec barre verticale :<br>`?filter=role:admin\|owner` |
| `POST /v2/sessions` | `POST /v3/tokens` | :white_check_mark: Prêt | 95 | 41 | Retourne un JWT courte durée<br>et un jeton de rafraîchissement |
| `GET /v2/reports/export` | `POST /v3/exports` | :warning: v2 dépréciée | 1840 | 310 | Retourne `202 Accepted` ;<br>interroger `Location` pour le fichier |

[^bench]: Mesuré avec `wrk2` sur des instances `c6i.2xlarge` (`8 vCPU`, `16 GiB RAM`, `us-east-1`) avec 500 connexions simultanées pendant 5 minutes.

    La terminaison TLS 1.3 en périphérie est restée active pendant les mesures v2 et v3.

## Correctif de configuration client

Mettez à jour les paramètres d'environnement client vers la v3 et changez le schéma d'authentification :

```diff
@@ -1,4 +1,5 @@
-base_url: https://api.example.com/v2
-auth_header: X-API-Key
-timeout_ms: 5000
+base_url: https://api.example.com/v3
+auth_scheme: Bearer
+timeout_ms: 2500
+retry_backoff: exponential
```

## Diagnostic

<details>
<summary>Exemple de réponse HTTP 401 d'un client v2 non migré</summary>

```http
HTTP/1.1 401 Unauthorized
Date: Wed, 01 Jul 2026 00:00:04 GMT
Content-Type: application/json
X-Request-Id: req_94f18c2e

{
  "error": "legacy_auth_removed",
  "message": "X-API-Key is no longer accepted after 2026-06-30",
  "docs_url": "https://api.example.com/docs/v3/auth"
}
```

</details>
````

## Partie 3 : Choix techniques expliqués

1. L'alignement à droite des colonnes numériques (`---:`) place `142` au-dessus de `68` et `1840` au-dessus de `310` sur le même bord, alors que l'alignement à gauche pour les chemins et centré pour les statuts sépare les identifiants des métriques.
2. L'échappement `\|` dans `` `?filter=role:admin\|owner` `` conserve l'exemple de filtre dans une seule colonne, parce que GFM découpe les cellules sur les `|` non échappés avant d'analyser les backticks.
3. La séparation entre `> [!CAUTION]` et `> [!TIP]` hiérarchise les priorités : l'arrêt de `X-API-Key` au `2026-07-01` provoque des échecs de production s'il est ignoré, tandis que le backoff exponentiel reste une recommandation d'exploitation.
4. La note de bas de page nommée et multi-lignes (`[^bench]`) préserve le protocole matériel (`c6i.2xlarge`, TLS 1.3) pour la reproductibilité sans élargir ni alourdir les cellules du tableau.
5. L'encapsulation de la réponse HTTP 401 dans `<details>` avec des lignes vides après `</summary>` et avant `</details>` évite de saturer la page par défaut tout en conservant la coloration syntaxique du bloc `http`.

---

[<< Retour à la leçon Jour 3](./README.md) | [🏠 Accueil](../README.md) | [Jour 4 >>](../04_Jour_Mermaid_Maths_Et_HTML/README.md)
