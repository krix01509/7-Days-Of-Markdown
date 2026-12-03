[🇬🇧 English](../../04_Day_Mermaid_Math_And_HTML/README.md) | **🇫🇷 Français**

[<< Jour 3](../03_Jour_Tableaux_Et_GFM/README.md) | [🏠 Accueil](../README.md) | [Jour 5 >>](../05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md)

# Jour 4 : Diagrammes Mermaid, mathématiques LaTeX et HTML pragmatique

**Durée estimée :** ~45 min

Les schémas d'architecture exportés en PNG deviennent obsolètes dès qu'un service change de nom, et leurs différences restent illisibles dans une pull request. GitHub effectue le rendu natif des diagrammes Mermaid, des équations LaTeX et d'un sous-ensemble sûr de balises HTML directement à partir de fichiers Markdown versionnés avec le code.

## Objectifs d'apprentissage

- Écrire des organigrammes, diagrammes de séquence et diagrammes d'états Mermaid sans erreur de syntaxe.
- Rédiger des formules LaTeX en ligne et en bloc tout en protégeant les symboles `$` littéraux.
- Utiliser les balises HTML autorisées par GitHub (`<kbd>`, `<sub>`, `<sup>`, `<div align="center">` et `<picture>`).
- Comprendre la structure d'URL des badges Shields.io et intégrer des badges SVG locaux.

## Diagrammes Mermaid

Placez vos définitions dans un bloc de code clôturé avec l'identifiant `mermaid`. GitHub génère automatiquement le SVG en thème clair comme en thème sombre.

### Organigrammes et règle des guillemets

Utilisez `flowchart LR` pour un flux de gauche à droite ou `flowchart TD` pour un graphe de haut en bas. Les délimiteurs choisissent la forme du nœud : `[texte]` trace un rectangle, `(texte)` trace une boîte arrondie et `{texte}` trace un losange de décision.

Dès qu'un libellé contient des parenthèses, deux points, des crochets ou des barres obliques, entourez le texte de guillemets doubles (`A["Cache (Redis)"]`). Sans guillemets, l'analyseur Mermaid interprète les parenthèses comme un changement de forme et échoue.

**Markdown brut (`flowchart LR`) :**

````markdown
```mermaid
flowchart LR
    Client([Client API]) --> GW["Passerelle (Envoy)"]
    GW --> Check{"Jeton valide ?"}
    Check -->|Oui| Cache["Cache (Redis)"]
    Check -->|Non| Reject(HTTP 401)
```
````

**Rendu :**

```mermaid
flowchart LR
    Client([Client API]) --> GW["Passerelle (Envoy)"]
    GW --> Check{"Jeton valide ?"}
    Check -->|Oui| Cache["Cache (Redis)"]
    Check -->|Non| Reject(HTTP 401)
```

Remplacer `LR` par `TD` empile les mêmes nœuds verticalement, ce qui reste plus lisible sur écran étroit ou pour des arbres de décision profonds.

**Markdown brut (`flowchart TD`) :**

````markdown
```mermaid
flowchart TD
    Req[Requête entrante] --> Limit{"Jetons >= 1 ?"}
    Limit -->|Oui| Allow(Transmettre au service)
    Limit -->|Non| Deny(Renvoyer HTTP 429)
```
````

**Rendu :**

```mermaid
flowchart TD
    Req[Requête entrante] --> Limit{"Jetons >= 1 ?"}
    Limit -->|Oui| Allow(Transmettre au service)
    Limit -->|Non| Deny(Renvoyer HTTP 429)
```

### Diagrammes de séquence

Un diagramme de séquence retrace l'ordre chronologique des appels entre composants. Déclarez les participants en tête pour associer des identifiants courts (`R`) à des noms complets (`Store (Redis)`). Utilisez `->>` pour les requêtes, `-->>` pour les réponses en pointillés et `alt` / `else` / `end` pour les branches conditionnelles.

**Markdown brut :**

````markdown
```mermaid
sequenceDiagram
    participant C as Client
    participant G as Passerelle
    participant R as Store (Redis)
    C->>G: GET /v3/accounts
    G->>R: DECR bucket:client_42
    alt jetons disponibles
        R-->>G: restant = 9
        G-->>C: 200 OK
    else seau vide
        R-->>G: restant = 0
        G-->>C: 429 Too Many Requests
    end
```
````

**Rendu :**

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Passerelle
    participant R as Store (Redis)
    C->>G: GET /v3/accounts
    G->>R: DECR bucket:client_42
    alt jetons disponibles
        R-->>G: restant = 9
        G-->>C: 200 OK
    else seau vide
        R-->>G: restant = 0
        G-->>C: 429 Too Many Requests
    end
```

### Diagrammes d'états

Utilisez `stateDiagram-v2` pour décrire le cycle de vie d'un objet ou d'une tâche. Le pseudo-état `[*]` marque l'entrée depuis l'état initial et la sortie vers la fin du cycle.

**Markdown brut :**

````markdown
```mermaid
stateDiagram-v2
    [*] --> Inactif
    Inactif --> Actif : demarrer
    Actif --> Termine : code_0
    Actif --> EnErreur : expiration
    EnErreur --> Inactif : relancer
    Termine --> [*]
```
````

**Rendu :**

```mermaid
stateDiagram-v2
    [*] --> Inactif
    Inactif --> Actif : demarrer
    Actif --> Termine : code_0
    Actif --> EnErreur : expiration
    EnErreur --> Inactif : relancer
    Termine --> [*]
```

## Notation mathématique avec LaTeX et KaTeX

GitHub interprète les expressions mathématiques LaTeX avec MathJax.

### Formules en ligne et formules en bloc

Encadrez une formule courte dans une phrase avec un seul dollar (`$...$`), sans espace contre les délimiteurs : `$ x $` ne déclenche pas toujours le rendu mathématique. Placez les équations autonomes entre deux lignes `$$` entourées de lignes vides.

Les primitives suivantes couvrent la majorité des spécifications techniques :

- Fractions : `\frac{a}{b}`
- Indices et exposants : `x_i`, `2^{10}`, `R_{max}`
- Lettres grecques : `\lambda`, `\sigma`, `\Delta`
- Sommes : `\sum_{i=1}^{n} x_i`
- Matrices : `\begin{pmatrix} a & b \\ c & d \end{pmatrix}`

**Markdown brut :**

```markdown
La recherche binaire s'exécute en $O(\log n)$ avec un taux d'échec $\lambda < 0.01$.

Erreur quadratique moyenne sur $n$ échantillons :

$$
\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2
$$

Matrice de rotation d'angle $\theta$ :

$$
R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}
$$
```

**Rendu :**

La recherche binaire s'exécute en $O(\log n)$ avec un taux d'échec $\lambda < 0.01$.

Erreur quadratique moyenne sur $n$ échantillons :

$$
\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2
$$

Matrice de rotation d'angle $\theta$ :

$$
R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}
$$

Lorsqu'une équation en bloc contient des symboles `$` littéraux ou plusieurs lignes `\begin{aligned}`, un bloc clôturé ```` ```math ```` produit le même rendu que `$$...$$` sans ambiguïté de délimiteur.

### Piège fréquent : échapper les signes dollar littéraux

Deux signes `$` non échappés dans un même paragraphe transforment le texte intermédiaire en formule cassée. Ce piège touche souvent les montants en dollars (`$100 ... $20`) et les variables shell (`$HOME ... $PATH`). Échappez les montants avec un antislash (`\$100`) et placez les variables d'environnement dans des backticks (`` `$HOME` ``).

**Markdown brut :**

```markdown
Incorrect : L'instance coûte $100 par mois et les instantanés ajoutent $20.

Montants échappés : L'instance coûte \$100 par mois et les instantanés ajoutent \$20 par mois.

Variables shell protégées : Ajoutez `$HOME/bin` à `$PATH` dans votre profil shell.
```

**Rendu :**

Montants échappés : L'instance coûte \$100 par mois et les instantanés ajoutent \$20 par mois.

Variables shell protégées : Ajoutez `$HOME/bin` à `$PATH` dans votre profil shell.

## HTML pragmatique en ligne

GitHub filtre tout HTML produit à partir du Markdown. Le filtre supprime `<style>`, `<script>`, les attributs `onclick` et le CSS en ligne `style="..."`, mais conserve les balises sémantiques et certains attributs ciblés (`align`, `width`, `height`, `media`, `open`).

### Touches clavier, indices et exposants

Utilisez `<kbd>` pour les raccourcis clavier et `<sub>` / `<sup>` pour les formules chimiques ou les puissances de deux directement dans un tableau HTML ou une phrase courte sans invoquer LaTeX.

**Markdown brut :**

```markdown
Ouvrez la palette de commandes avec <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>.

L'eau (H<sub>2</sub>O) bout à 100 °C, et 2<sup>10</sup> vaut 1024 octets.
```

**Rendu :**

Ouvrez la palette de commandes avec <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>.

L'eau (H<sub>2</sub>O) bout à 100 °C, et 2<sup>10</sup> vaut 1024 octets.

### En-têtes centrés

Comme GitHub retire les styles CSS `text-align: center`, `<div align="center">` reste le moyen standard de centrer une bannière, un titre de projet et une rangée de badges en tête d'un `README.md`. Écrivez des balises HTML à l'intérieur de `<div align="center">`, ou encadrez tout bloc Markdown interne par des lignes vides pour que CommonMark l'analyse.

**Markdown brut :**

```html
<div align="center">
  <img src="../../assets/markdown-workflow.svg" alt="Flux Docs-as-Code" width="520">
  <h3>Chaîne Docs-as-Code</h3>
  <img src="../../assets/badge-sample.svg" alt="markdown: mastered">
</div>
```

**Rendu :**

<div align="center">
  <img src="../../assets/markdown-workflow.svg" alt="Flux Docs-as-Code" width="520">
  <h3>Chaîne Docs-as-Code</h3>
  <img src="../../assets/badge-sample.svg" alt="markdown: mastered">
</div>

### Images adaptatives selon le thème clair ou sombre

Une capture d'écran à fond transparent ou blanc devient parfois illisible en mode sombre. Enveloppez vos schémas dans `<picture>` avec `<source media="(prefers-color-scheme: dark)">` et `<source media="(prefers-color-scheme: light)">` pour adapter automatiquement le fichier chargé au thème du lecteur. Stockez vos deux variantes dans `assets/` et conservez une balise `<img>` de secours pour les clients sans support `<picture>`.

**Markdown brut :**

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/markdown-workflow.svg">
  <source media="(prefers-color-scheme: light)" srcset="../../assets/markdown-workflow.svg">
  <img alt="Schéma du flux Docs-as-Code" src="../../assets/markdown-workflow.svg" width="520">
</picture>
```

**Rendu :**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../assets/markdown-workflow.svg">
  <source media="(prefers-color-scheme: light)" srcset="../../assets/markdown-workflow.svg">
  <img alt="Schéma du flux Docs-as-Code" src="../../assets/markdown-workflow.svg" width="520">
</picture>

### Anatomie d'un badge et SVG locaux

Les badges Shields.io suivent une structure d'URL composée d'une étiquette, d'un message, d'une couleur et de paramètres facultatifs :

```text
https://img.shields.io/badge/<LABEL>-<MESSAGE>-<COLOR>?style=flat-square&logo=github
```

Les services distants peuvent limiter les requêtes ou casser hors ligne, alors qu'un SVG local versionné dans `assets/` s'affiche sans dépendance réseau.

**Markdown brut :**

```markdown
![markdown: mastered](../../assets/badge-sample.svg)
```

**Rendu :**

![markdown: mastered](../../assets/badge-sample.svg)

## Mini-projet 4 : Spécification technique d'un limiteur de débit par seau à jetons

Transformez les notes brutes ci-dessous en une spécification technique complète avec Mermaid, LaTeX et HTML autorisé sur GitHub.

````text
Spécification technique : Limiteur de débit par seau à jetons (Token Bucket)
Métadonnées : service rate-limiter, v2.4 stable, utiliser le badge local ../../assets/badge-sample.svg et le schéma ../../assets/markdown-workflow.svg dans un en-tête centré.

Flux d'une requête :
1. Le client envoie une requête HTTP à la passerelle API.
2. La passerelle API interroge Store (Redis) pour lire le seau de jetons du client.
3. Si jetons >= 1, Redis décrémente 1 jeton et renvoie le solde restant ; la passerelle transmet la requête à l'API amont et renvoie 200 OK.
4. Sinon Redis renvoie 0 jeton ; la passerelle bloque la requête et renvoie 429 Too Many Requests avec l'en-tête Retry-After.

États du seau :
- Démarre à l'état Plein (B jetons).
- Consommer un jeton fait passer de Plein à Disponible.
- Consommer le dernier jeton (jetons == 0) fait passer de Disponible à Limite.
- Les ticks de remplissage ramènent Limite vers Disponible dès que jetons >= 1, puis Disponible vers Plein lorsque la capacité B est atteinte.

Modèle mathématique :
- Taux de remplissage : r (jetons/s), capacité maximale : B, temps écoulé : delta_t = t_now - t_last.
- Jetons disponibles à l'instant t : T(t) = min(B, T_last + r * (t_now - t_last)).
- Durée d'attente quand le seau est vide : W = (1 - T(t)) / r secondes.

Coût et empreinte mémoire :
- Rejeter les pics en périphérie coûte $0 en calcul amont, alors qu'un trafic non régulé coûte $450 par tranche de 10 millions d'appels excédentaires.
- Capacité : 2^16 (65 536) seaux actifs tiennent sous 16 MiB dans Redis.

Raccourcis CLI pour les tests de charge locaux :
- Ctrl + C : arrêter le générateur de charge
- Ctrl + Shift + R : vider les clés de limitation dans Redis
- Alt + T : activer ou couper la trace détaillée des requêtes
````

### Liste des exigences

- [ ] Construire un en-tête centré `<div align="center">` avec le titre, `<picture>` pointant vers `../../assets/markdown-workflow.svg` et le badge local `../../assets/badge-sample.svg`.
- [ ] Tracer un `sequenceDiagram` Mermaid avec `Client`, `Passerelle`, `Store (Redis)` et `API amont`, incluant une branche `alt` / `else` pour `200 OK` vs `429 Too Many Requests`.
- [ ] Tracer un `stateDiagram-v2` Mermaid pour les transitions entre `Plein`, `Disponible` et `Limite`.
- [ ] Formater les équations $T(t)$ et $W$ en LaTeX (`$$...$$` et symboles en ligne), et échapper les montants littéraux `$0` et `$450` (`\$0`, `\$450`).
- [ ] Utiliser `<sup>` pour `2<sup>16</sup>` et `<kbd>` pour les raccourcis clavier.

Comparez votre résultat avec la solution de référence : [./solution_04.md](./solution_04.md).

---

[<< Jour 3](../03_Jour_Tableaux_Et_GFM/README.md) | [🏠 Accueil](../README.md) | [Jour 5 >>](../05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md)
