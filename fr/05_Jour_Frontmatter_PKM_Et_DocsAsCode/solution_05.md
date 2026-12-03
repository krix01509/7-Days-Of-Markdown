[🇬🇧 English](../../05_Day_Frontmatter_PKM_And_DocsAsCode/solution_05.md) | **🇫🇷 Français**

[<< Retour à la leçon Jour 5](./README.md) | [🏠 Accueil](../README.md) | [Jour 6 >>](../06_Jour_Qualite_Slides_Et_Publication/README.md)

# Solution 05 : ADR portable avec frontmatter YAML

Ce corrigé transforme les notes brutes en un fichier ADR autonome (`014-redis-session-store.md`) muni d'un frontmatter YAML valide, d'une syntaxe GFM portable et de renvois internes cohérents.

> [!NOTE]
> Dans la Partie 1 ci-dessous, le frontmatter YAML de la ligne 1 est affiché sous forme du tableau de métadonnées que GitHub génère en tête d'un fichier autonome, et les liens internes pointent vers les sections de cette page afin d'éviter tout lien mort. La Partie 2 fournit le source brut complet commençant à la ligne 1.

---

## Partie 1 : Document final rendu

| title | date | slug | draft | status | authors | tags |
| --- | --- | --- | --- | --- | --- | --- |
| ADR-014 : Migrer le stockage des sessions de PostgreSQL vers Redis | 2026-03-18 | /adr/014-redis-session-store | false | Accepté | nadia-kone, samir-patel | architecture, redis, sessions |

# ADR-014 : Migrer le stockage des sessions de PostgreSQL vers Redis

- **Statut :** Accepté
- **Date :** 2026-03-18
- **Auteurs :** Nadia Kone, Samir Patel
- **Classification :** `architecture/stockage`, `adr/accepte`

## Contexte

La table `user_sessions` dans PostgreSQL a atteint 42 000 écritures/sec pendant les pics de connexion du matin. La contention sur les verrous de ligne lors de `UPDATE expires_at` a porté la latence p99 de lecture à 140 ms. Les réplicas en lecture n'ont pas soulagé le nœud primaire, car chaque requête authentifiée met à jour la date d'expiration (voir le [tableau des compromis](#comparaison-des-compromis)).

## Décision

Déplacer les jetons de session éphémères (TTL de 24 heures) vers un cluster Redis à 3 nœuds configuré avec persistance AOF (`appendfsync everysec`). Conserver l'historique d'audit long terme et le journal de révocation des refresh tokens dans PostgreSQL.

> [!WARNING]
> Plafonnez la mémoire Redis à 32 Go et configurez `maxmemory-policy` sur `volatile-ttl` avant la bascule. Sans `volatile-ttl`, de nouvelles écritures de session échouent dès saturation mémoire. Voir les mesures de bascule dans [Conséquences](#conséquences).

## Comparaison des compromis

| Option | Latence p99 | Persistance et durabilité | Révocation des jetons | Coût d'exploitation |
| --- | --- | --- | --- | --- |
| PostgreSQL (existant) | 140 ms | Durabilité ACID synchrone | `DELETE` SQL direct | Forte charge IOPS sur le primaire |
| Cluster Redis (retenu) | 1,8 ms | AOF (`appendfsync everysec`, fenêtre 1 s) | Expiration TTL + `DEL` explicite | Coût RAM (32 Go) et suivi du cluster |
| JWT stateless | < 0,5 ms | Aucune (jeton signé localement) | Impose tout de même une liste noire centrale | Coût de stockage minimal |

## Conséquences

### Gains attendus

- La latence p99 de lecture de session passe de 140 ms à 1,8 ms.
- Les IOPS d'écriture sur le nœud primaire PostgreSQL diminuent de 65 % aux heures de pointe.

### Risques et mesures d'atténuation

- **Plafond mémoire de 32 Go :** Activer la politique d'éviction `volatile-ttl` et déclencher une alerte à 75 % d'occupation RAM.
- **Double écriture sur 14 jours :** Lire depuis Redis avec repli vers PostgreSQL durant la transition, puis appliquer la procédure de bascule décrite dans le runbook d'équipe (`runbook-failover-redis.md`).

## Note de portabilité : GFM, Obsidian et Docusaurus

| Élément | Choix portable retenu | Équivalent Obsidian | Équivalent Docusaurus |
| --- | --- | --- | --- |
| Frontmatter | YAML standard (`title`, `date`, `slug`, `tags`) | Lu nativement comme Propriétés | Lu par le plugin docs MDX |
| Encart d'alerte | `> [!WARNING]` | `> [!warning]+` (support natif + option de pliage) | `:::warning` ... `:::` |
| Liens internes | Liens relatifs et `#ancre-de-titre` | `[[note#Titre\|alias]]` | Liens `.md` relatifs résolus vers `slug` |

---

## Partie 2 : Code source Markdown complet

````markdown
---
title: "ADR-014 : Migrer le stockage des sessions de PostgreSQL vers Redis"
date: 2026-03-18
slug: /adr/014-redis-session-store
draft: false
status: Accepté
authors:
  - nadia-kone
  - samir-patel
tags:
  - architecture
  - redis
  - sessions
---

# ADR-014 : Migrer le stockage des sessions de PostgreSQL vers Redis

- **Statut :** Accepté
- **Date :** 2026-03-18
- **Auteurs :** Nadia Kone, Samir Patel
- **Classification :** `architecture/stockage`, `adr/accepte`

## Contexte

La table `user_sessions` dans PostgreSQL a atteint 42 000 écritures/sec pendant les pics de connexion du matin. La contention sur les verrous de ligne lors de `UPDATE expires_at` a porté la latence p99 de lecture à 140 ms. Les réplicas en lecture n'ont pas soulagé le nœud primaire, car chaque requête authentifiée met à jour la date d'expiration (voir le [tableau des compromis](#comparaison-des-compromis)).

## Décision

Déplacer les jetons de session éphémères (TTL de 24 heures) vers un cluster Redis à 3 nœuds configuré avec persistance AOF (`appendfsync everysec`). Conserver l'historique d'audit long terme et le journal de révocation des refresh tokens dans PostgreSQL.

> [!WARNING]
> Plafonnez la mémoire Redis à 32 Go et configurez `maxmemory-policy` sur `volatile-ttl` avant la bascule. Sans `volatile-ttl`, de nouvelles écritures de session échouent dès saturation mémoire. Voir les mesures de bascule dans [Conséquences](#conséquences).

## Comparaison des compromis

| Option | Latence p99 | Persistance et durabilité | Révocation des jetons | Coût d'exploitation |
| --- | --- | --- | --- | --- |
| PostgreSQL (existant) | 140 ms | Durabilité ACID synchrone | `DELETE` SQL direct | Forte charge IOPS sur le primaire |
| Cluster Redis (retenu) | 1,8 ms | AOF (`appendfsync everysec`, fenêtre 1 s) | Expiration TTL + `DEL` explicite | Coût RAM (32 Go) et suivi du cluster |
| JWT stateless | < 0,5 ms | Aucune (jeton signé localement) | Impose tout de même une liste noire centrale | Coût de stockage minimal |

## Conséquences

### Gains attendus

- La latence p99 de lecture de session passe de 140 ms à 1,8 ms.
- Les IOPS d'écriture sur le nœud primaire PostgreSQL diminuent de 65 % aux heures de pointe.

### Risques et mesures d'atténuation

- **Plafond mémoire de 32 Go :** Activer la politique d'éviction `volatile-ttl` et déclencher une alerte à 75 % d'occupation RAM.
- **Double écriture sur 14 jours :** Lire depuis Redis avec repli vers PostgreSQL durant la transition, puis appliquer la procédure de bascule décrite dans le runbook d'équipe (`runbook-failover-redis.md`).

## Note de portabilité : GFM, Obsidian et Docusaurus

| Élément | Choix portable retenu | Équivalent Obsidian | Équivalent Docusaurus |
| --- | --- | --- | --- |
| Frontmatter | YAML standard (`title`, `date`, `slug`, `tags`) | Lu nativement comme Propriétés | Lu par le plugin docs MDX |
| Encart d'alerte | `> [!WARNING]` | `> [!warning]+` (support natif + option de pliage) | `:::warning` ... `:::` |
| Liens internes | Liens relatifs et `#ancre-de-titre` | `[[note#Titre\|alias]]` | Liens `.md` relatifs résolus vers `slug` |
````

---

## Partie 3 : Points techniques à retenir

1. **Guillemets autour des deux-points dans `title` :** La chaîne `ADR-014 : Migrer...` contient deux-points suivis d'un espace ; sans guillemets doubles, un parseur YAML tente d'y lire une clé imbriquée.
2. **Suppression des liens wiki et des `#tags` inline :** Déplacer `#architecture/stockage` dans le YAML et les mentions de code supprime la dépendance à Obsidian tout en préservant l'indexation sous Git, Hugo ou Docusaurus.
3. **Compatibilité directe des alertes GFM :** `> [!WARNING]` s'affiche proprement sur GitHub et dans Obsidian sans étape de compilation, tandis que des plugins comme `remark-github-beta-blockquote-admonitions` le convertissent en encart stylisé au moment du build Docusaurus.
4. **Échappement du pipe dans les tableaux :** Notez `[[note#Titre\|alias]]` dans la colonne Obsidian ; un caractère `|` non échappé casserait l'alignement des colonnes.

---

[<< Retour à la leçon Jour 5](./README.md) | [🏠 Accueil](../README.md) | [Jour 6 >>](../06_Jour_Qualite_Slides_Et_Publication/README.md)
