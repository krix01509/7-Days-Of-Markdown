**🇬🇧 English** | [🇫🇷 Français](../fr/05_Jour_Frontmatter_PKM_Et_DocsAsCode/solution_05.md)

[<< Back to Day 5 Lesson](./README.md) | [🏠 Home](../README.md) | [Day 6 >>](../06_Day_Linting_Slides_And_Publishing/README.md)

# Solution 05: Portable ADR with YAML Frontmatter

This solution formats the raw PostgreSQL-to-Redis session notes into a standalone ADR file (`014-redis-session-store.md`) using valid YAML frontmatter, portable GFM syntax, and explicit cross-references.

> [!NOTE]
> In Part 1 below, the YAML frontmatter from line 1 is displayed as the metadata table GitHub renders at the top of a standalone file, and cross-references link to sections inside this page so every link resolves cleanly. Part 2 shows the exact standalone `.md` source starting at line 1.

---

## Part 1: Rendered target document

| title | date | slug | draft | status | authors | tags |
| --- | --- | --- | --- | --- | --- | --- |
| ADR-014: Migrate Session Storage from PostgreSQL to Redis | 2026-03-18 | /adr/014-redis-session-store | false | Accepted | nadia-kone, samir-patel | architecture, redis, sessions |

# ADR-014: Migrate session storage from PostgreSQL to Redis

- **Status:** Accepted
- **Date:** 2026-03-18
- **Authors:** Nadia Kone, Samir Patel
- **Classification:** `architecture/storage`, `adr/accepted`

## Context

The `user_sessions` table in PostgreSQL reached 42,000 writes/sec during morning login peaks. Row lock contention on `UPDATE expires_at` pushed p99 session lookup latency to 140 ms. Read replicas did not relieve the primary node because every authenticated request refreshed the expiry timestamp (see [Trade-offs comparison](#trade-offs-comparison) for the bottleneck profile).

## Decision

Move ephemeral user session tokens (24-hour TTL) to a 3-node Redis Cluster configured with AOF persistence (`appendfsync everysec`). Keep long-lived audit history and refresh-token revocation logs in PostgreSQL.

> [!WARNING]
> Cap Redis memory at 32 GB and set `maxmemory-policy` to `volatile-ttl` before cutover. Without `volatile-ttl`, active session keys can fail writes once memory fills. See [Consequences](#consequences) for rollout safeguards.

## Trade-offs comparison

| Option | p99 latency | Persistence and durability | Token revocation | Operational cost |
| --- | --- | --- | --- | --- |
| PostgreSQL (previous) | 140 ms | Synchronous ACID durability | Direct SQL `DELETE` | High primary write IOPS |
| Redis Cluster (chosen) | 1.8 ms | AOF (`appendfsync everysec`, 1s window) | TTL expiry plus explicit `DEL` | 32 GB RAM cluster overhead |
| Stateless JWT | < 0.5 ms | None (signed payload only) | Requires central denylist anyway | Lowest storage overhead |

## Consequences

### Positive outcomes

- p99 session lookup latency drops from 140 ms to 1.8 ms.
- Primary PostgreSQL write IOPS drops by 65% during peak login windows.

### Risks and mitigations

- **32 GB RAM ceiling:** Enforce `volatile-ttl` eviction and alert at 75% memory utilization.
- **14-day dual-write migration:** Read from Redis with PostgreSQL fallback during the transition window, then follow the failover drill documented in the team runbook (`redis-failover-runbook.md`).

## Portability note: GFM vs. Obsidian vs. Docusaurus

| Construct | Portable choice used here | Obsidian equivalent | Docusaurus equivalent |
| --- | --- | --- | --- |
| Frontmatter | Standard YAML (`title`, `date`, `slug`, `tags`) | Same YAML parsed as Properties | Same YAML read by MDX doc plugin |
| Warning box | `> [!WARNING]` | `> [!warning]+` (native support, plus fold toggle) | `:::warning` ... `:::` |
| Internal links | Relative links and `#heading-slug` | `[[note#Heading\|alias]]` | Relative `.md` links resolved to `slug` |

---

## Part 2: Complete raw Markdown source

````markdown
---
title: "ADR-014: Migrate Session Storage from PostgreSQL to Redis"
date: 2026-03-18
slug: /adr/014-redis-session-store
draft: false
status: Accepted
authors:
  - nadia-kone
  - samir-patel
tags:
  - architecture
  - redis
  - sessions
---

# ADR-014: Migrate session storage from PostgreSQL to Redis

- **Status:** Accepted
- **Date:** 2026-03-18
- **Authors:** Nadia Kone, Samir Patel
- **Classification:** `architecture/storage`, `adr/accepted`

## Context

The `user_sessions` table in PostgreSQL reached 42,000 writes/sec during morning login peaks. Row lock contention on `UPDATE expires_at` pushed p99 session lookup latency to 140 ms. Read replicas did not relieve the primary node because every authenticated request refreshed the expiry timestamp (see [Trade-offs comparison](#trade-offs-comparison) for the bottleneck profile).

## Decision

Move ephemeral user session tokens (24-hour TTL) to a 3-node Redis Cluster configured with AOF persistence (`appendfsync everysec`). Keep long-lived audit history and refresh-token revocation logs in PostgreSQL.

> [!WARNING]
> Cap Redis memory at 32 GB and set `maxmemory-policy` to `volatile-ttl` before cutover. Without `volatile-ttl`, active session keys can fail writes once memory fills. See [Consequences](#consequences) for rollout safeguards.

## Trade-offs comparison

| Option | p99 latency | Persistence and durability | Token revocation | Operational cost |
| --- | --- | --- | --- | --- |
| PostgreSQL (previous) | 140 ms | Synchronous ACID durability | Direct SQL `DELETE` | High primary write IOPS |
| Redis Cluster (chosen) | 1.8 ms | AOF (`appendfsync everysec`, 1s window) | TTL expiry plus explicit `DEL` | 32 GB RAM cluster overhead |
| Stateless JWT | < 0.5 ms | None (signed payload only) | Requires central denylist anyway | Lowest storage overhead |

## Consequences

### Positive outcomes

- p99 session lookup latency drops from 140 ms to 1.8 ms.
- Primary PostgreSQL write IOPS drops by 65% during peak login windows.

### Risks and mitigations

- **32 GB RAM ceiling:** Enforce `volatile-ttl` eviction and alert at 75% memory utilization.
- **14-day dual-write migration:** Read from Redis with PostgreSQL fallback during the transition window, then follow the failover drill documented in the team runbook (`redis-failover-runbook.md`).

## Portability note: GFM vs. Obsidian vs. Docusaurus

| Construct | Portable choice used here | Obsidian equivalent | Docusaurus equivalent |
| --- | --- | --- | --- |
| Frontmatter | Standard YAML (`title`, `date`, `slug`, `tags`) | Same YAML parsed as Properties | Same YAML read by MDX doc plugin |
| Warning box | `> [!WARNING]` | `> [!warning]+` (native support, plus fold toggle) | `:::warning` ... `:::` |
| Internal links | Relative links and `#heading-slug` | `[[note#Heading\|alias]]` | Relative `.md` links resolved to `slug` |
````

---

## Part 3: Engineering takeaways

1. **Quoting colons inside YAML `title`:** `ADR-014: Migrate...` contains a colon followed by a space, which YAML interprets as a nested mapping unless wrapped in double quotes.
2. **Replacing wikilinks and inline hashtags:** Moving `#architecture/storage` into YAML `tags` and inline code removes Obsidian-only syntax while preserving searchability across Git, Hugo, and Docusaurus.
3. **Choosing GFM alerts over `:::warning`:** `> [!WARNING]` renders cleanly on GitHub and inside Obsidian without a build step, and static site plugins like `remark-github-beta-blockquote-admonitions` convert it into styled Docusaurus or Starlight cards at build time.
4. **Escaping pipes inside Markdown table cells:** Notice `[[note#Heading\|alias]]` inside the comparison table; an unescaped `|` inside a table cell splits the cell into an extra column.

---

[<< Back to Day 5 Lesson](./README.md) | [🏠 Home](../README.md) | [Day 6 >>](../06_Day_Linting_Slides_And_Publishing/README.md)
