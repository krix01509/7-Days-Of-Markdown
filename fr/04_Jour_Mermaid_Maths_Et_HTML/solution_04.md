[🇬🇧 English](../../04_Day_Mermaid_Math_And_HTML/solution_04.md) | **🇫🇷 Français**

[<< Retour à la leçon Jour 4](./README.md) | [🏠 Accueil](../README.md) | [Jour 5 >>](../05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md)

# Solution 04 : Spécification du limiteur de débit par seau à jetons

## Partie 1 : Document final rendu

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/markdown-workflow.svg">
    <source media="(prefers-color-scheme: light)" srcset="../../assets/markdown-workflow.svg">
    <img src="../../assets/markdown-workflow.svg" alt="Schéma d'architecture du limiteur de débit" width="540">
  </picture>
  <h3>Limiteur de débit par seau à jetons : spécification technique</h3>
  <p>Service : <code>rate-limiter</code> (v2.4 stable)</p>
  <img src="../../assets/badge-sample.svg" alt="markdown: mastered">
</div>

#### Séquence d'une requête

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Passerelle API
    participant R as Store (Redis)
    participant U as API amont
    C->>G: Requête HTTP
    G->>R: Vérifier et décrémenter le seau
    alt jetons >= 1
        R-->>G: Autoriser (solde restant)
        G->>U: Transmettre la requête
        U-->>G: 200 OK
        G-->>C: 200 OK
    else jetons < 1
        R-->>G: Rejeter (0 restant)
        G-->>C: 429 Too Many Requests + Retry-After
    end
```

#### Machine à états du seau

```mermaid
stateDiagram-v2
    [*] --> Plein
    Plein --> Disponible : consommer_jeton
    Disponible --> Limite : jetons == 0
    Limite --> Disponible : remplissage (jetons >= 1)
    Disponible --> Plein : capacite_atteinte (B)
```

#### Modèle mathématique

Soient $r$ le taux de remplissage en jetons par seconde, $B$ la capacité maximale de rafale et $\Delta t = t_{\text{now}} - t_{\text{last}}$ l'intervalle écoulé depuis la dernière mise à jour.

Nombre de jetons disponibles $T(t)$ à l'instant $t$ :

$$
T(t) = \min\left(B,\; T_{\text{last}} + r \cdot (t_{\text{now}} - t_{\text{last}})\right)
$$

Lorsque $T(t) < 1$, la durée d'attente requise $W$ en secondes avant le prochain jeton disponible vaut :

$$
W = \frac{1 - T(t)}{r}
$$

#### Coût et empreinte mémoire

Rejeter les rafales excédentaires en périphérie coûte \$0 de calcul amont, alors qu'un trafic non régulé coûte \$450 par tranche de 10 millions d'appels excédentaires. Chaque clé stocke deux nombres 64 bits, donc 2<sup>16</sup> (65 536) seaux actifs tiennent sous 16 MiB en mémoire Redis.

#### Raccourcis CLI pour les tests locaux

| Action | Raccourci |
| :--- | :--- |
| Arrêter le générateur de charge | <kbd>Ctrl</kbd> + <kbd>C</kbd> |
| Vider les clés de limitation Redis | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> |
| Activer ou couper la trace détaillée | <kbd>Alt</kbd> + <kbd>T</kbd> |

## Partie 2 : Code source Markdown complet

````markdown
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/markdown-workflow.svg">
    <source media="(prefers-color-scheme: light)" srcset="../../assets/markdown-workflow.svg">
    <img src="../../assets/markdown-workflow.svg" alt="Schéma d'architecture du limiteur de débit" width="540">
  </picture>
  <h1>Limiteur de débit par seau à jetons : spécification technique</h1>
  <p>Service : <code>rate-limiter</code> (v2.4 stable)</p>
  <img src="../../assets/badge-sample.svg" alt="markdown: mastered">
</div>

## Séquence d'une requête

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Passerelle API
    participant R as Store (Redis)
    participant U as API amont
    C->>G: Requête HTTP
    G->>R: Vérifier et décrémenter le seau
    alt jetons >= 1
        R-->>G: Autoriser (solde restant)
        G->>U: Transmettre la requête
        U-->>G: 200 OK
        G-->>C: 200 OK
    else jetons < 1
        R-->>G: Rejeter (0 restant)
        G-->>C: 429 Too Many Requests + Retry-After
    end
```

## Machine à états du seau

```mermaid
stateDiagram-v2
    [*] --> Plein
    Plein --> Disponible : consommer_jeton
    Disponible --> Limite : jetons == 0
    Limite --> Disponible : remplissage (jetons >= 1)
    Disponible --> Plein : capacite_atteinte (B)
```

## Modèle mathématique

Soient $r$ le taux de remplissage en jetons par seconde, $B$ la capacité maximale de rafale et $\Delta t = t_{\text{now}} - t_{\text{last}}$ l'intervalle écoulé depuis la dernière mise à jour.

Nombre de jetons disponibles $T(t)$ à l'instant $t$ :

$$
T(t) = \min\left(B,\; T_{\text{last}} + r \cdot (t_{\text{now}} - t_{\text{last}})\right)
$$

Lorsque $T(t) < 1$, la durée d'attente requise $W$ en secondes avant le prochain jeton disponible vaut :

$$
W = \frac{1 - T(t)}{r}
$$

## Coût et empreinte mémoire

Rejeter les rafales excédentaires en périphérie coûte \$0 de calcul amont, alors qu'un trafic non régulé coûte \$450 par tranche de 10 millions d'appels excédentaires. Chaque clé stocke deux nombres 64 bits, donc 2<sup>16</sup> (65 536) seaux actifs tiennent sous 16 MiB en mémoire Redis.

## Raccourcis CLI pour les tests locaux

| Action | Raccourci |
| :--- | :--- |
| Arrêter le générateur de charge | <kbd>Ctrl</kbd> + <kbd>C</kbd> |
| Vider les clés de limitation Redis | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> |
| Activer ou couper la trace détaillée | <kbd>Alt</kbd> + <kbd>T</kbd> |
````

## Partie 3 : Choix techniques expliqués

1. Associer `sequenceDiagram` et `stateDiagram-v2` sépare la chronologie réseau des transitions internes : le diagramme de séquence détaille les branches `alt` / `else` entre Redis et l'API amont, tandis que la machine à états fixe les passages entre `Plein`, `Disponible` et `Limite`.
2. Déclarer `participant R as Store (Redis)` garde les flèches concises (`G->>R`) tout en évitant la syntaxe de forme des organigrammes qui interprète mal les parenthèses non entourées de guillemets.
3. Échapper `\$0` et `\$450` empêche KaTeX de transformer le texte entre les deux montants en formule en ligne, tandis que les équations $T(t)$ et $W$ restent isolées dans des blocs `$$...$$` entourés de lignes vides.
4. Écrire des balises HTML dans `<div align="center">` avec `<picture>`, `width` et `<kbd>` respecte strictement la liste blanche du filtre GitHub sans recourir à des feuilles de style ni à JavaScript externe.

---

[<< Retour à la leçon Jour 4](./README.md) | [🏠 Accueil](../README.md) | [Jour 5 >>](../05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md)
