**🇬🇧 English** | [🇫🇷 Français](../fr/05_Jour_Frontmatter_PKM_Et_DocsAsCode/README.md)

[<< Day 4](../04_Day_Mermaid_Math_And_HTML/README.md) | [🏠 Home](../README.md) | [Day 6 >>](../06_Day_Linting_Slides_And_Publishing/README.md)

# Day 5: YAML frontmatter, PKM flavors, and Docs-as-Code

**Estimated time:** ~40 minutes

## Learning objectives

- Place YAML frontmatter on line 1 so GitHub and static site generators parse document metadata cleanly.
- Read and write personal knowledge management (PKM) extensions from Obsidian and Logseq, including wikilinks, embeds, nested tags, and collapsible callouts.
- Use Docs-as-Code extensions from Docusaurus, MkDocs Material, VitePress, and Astro Starlight such as admonitions and MDX components.
- Keep technical notes portable across Git, Obsidian, and web documentation sites without vendor lock-in.

---

## 1. YAML frontmatter

Markdown covers document structure and prose, while static site generators (Hugo, Jekyll, Astro) and note apps need structured metadata: publication dates, URL slugs, author names, and draft flags. YAML frontmatter attaches those fields at the top of a `.md` file between two lines of three hyphens (`---`).

The opening `---` delimiter must appear on **line 1, column 1**. Any text, blank line, or HTML comment above it breaks frontmatter parsing.

### Raw Markdown (starting on line 1 of `session-migration.md`)

````markdown
---
title: Migrating Session Storage to Redis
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

# Migrating Session Storage to Redis

Primary database write contention dropped by 65% after moving ephemeral sessions out of PostgreSQL.
````

### Rendered output on GitHub

GitHub detects valid YAML frontmatter on line 1 and turns it into a compact metadata table above the document body. Static site generators hide the YAML block from visible output and read its fields to set `<title>`, build tag pages, sort posts by `date`, and skip files marked `draft: true` during production builds.

| title | date | slug | draft | authors | tags |
| --- | --- | --- | --- | --- | --- |
| Migrating Session Storage to Redis | 2026-03-18 | /adr/014-redis-session-store | false | nadia-kone, samir-patel | architecture, redis, performance |

# Migrating Session Storage to Redis

Primary database write contention dropped by 65% after moving ephemeral sessions out of PostgreSQL.

### The line-1 pitfall

If an author puts a comment or heading before the opening `---`, parsers treat the second `---` as a Setext H2 underline or horizontal rule, leaking raw metadata into the published page.

**Raw Markdown (broken frontmatter):**

````markdown
<!-- internal draft -->
---
title: Broken Metadata
date: 2026-03-18
---
````

**Rendered output on GitHub:**

<!-- internal draft -->
---
title: Broken Metadata
date: 2026-03-18
---

Because line 1 holds an HTML comment, GitHub renders the first `---` as a horizontal rule, prints `title: Broken Metadata` as body text, and turns `date: 2026-03-18` into an unintended Setext H2 heading because `---` sits directly beneath it.

> [!TIP]
> Quote YAML string values that contain colons followed by a space (for example, `title: "ADR-014: Redis Session Store"`). Unquoted colons trigger YAML syntax errors in Hugo, Jekyll, and GitHub's metadata viewer.

---

## 2. PKM flavors: Obsidian, Logseq, and Zettelkasten

Personal knowledge management tools treat a folder of Markdown files as a connected graph. Obsidian and Logseq extend CommonMark with faster internal linking, transclusion, and folding callouts.

### Wikilinks, section links, and display aliases

Standard Markdown links require relative file paths. Obsidian adds double-bracket wikilinks so you can link by filename anywhere in a vault, jump to a heading with `#`, and customize visible text with `|`.

**Raw Markdown:**

```markdown
See [[postgres-tuning]] for vacuum settings.
Check [[postgres-tuning#Connection Pooling|pool sizing]] before changing worker counts.
```

**Rendered output:**

- **In Obsidian:** Both targets turn into clickable internal links (`postgres-tuning` and `pool sizing`) and appear automatically in the target note's Backlinks pane.
- **On GitHub:** GitHub does not parse double brackets, so the line appears literally as:

> See [[postgres-tuning]] for vacuum settings.
> Check [[postgres-tuning#Connection Pooling|pool sizing]] before changing worker counts.

### Note and block embeds (transclusion)

Adding an exclamation mark (`!`) before a wikilink embeds the full note or a single section inline inside the current document.

**Raw Markdown:**

```markdown
## Shared deployment warnings

![[deployment-checklist#Rollback Window]]
```

**Rendered output:**

- **In Obsidian:** The `Rollback Window` section from `deployment-checklist.md` appears directly inside the page inside a subtle framed container. Editing the source file updates every note that embeds it.
- **On GitHub:** GitHub leaves the syntax unparsed as literal text:

> ## Shared deployment warnings
>
> ![[deployment-checklist#Rollback Window]]

### Nested tags

Obsidian and Logseq index `#tag/subtopic` strings inside body prose as clickable taxonomy filters, while GitHub treats `#` inside a sentence as plain characters.

**Raw Markdown:**

```markdown
Status: #status/accepted
Area: #architecture/storage/redis
```

**Rendered output:**

- **In Obsidian:** Creates a tree in the Tags sidebar (`architecture` -> `storage` -> `redis`) for one-click vault filtering.
- **On GitHub:** Displays plain text:

> Status: #status/accepted
> Area: #architecture/storage/redis

Always keep `#tags` out of column 1 if followed by a space, because `# status` becomes a level-1 heading in CommonMark.

### Obsidian callouts vs. GitHub alerts

GitHub and Obsidian both build callouts on top of blockquotes (`>`). GitHub supports five fixed keywords (`NOTE`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`). Obsidian accepts dozens of types (such as `info`, `abstract`, `todo`, `bug`) plus custom titles and `+` (expanded by default) or `-` (collapsed by default) fold markers.

**Raw Markdown (Obsidian collapsible callout vs. GFM alert):**

```markdown
> [!abstract]- Migration timeline (collapsed in Obsidian)
> Dual writes start on April 1 and cutover completes on April 15.

> [!NOTE]
> Dual writes start on April 1 and cutover completes on April 15.
```

**Rendered output on GitHub:**

> [!abstract]- Migration timeline (collapsed in Obsidian)
> Dual writes start on April 1 and cutover completes on April 15.

> [!NOTE]
> Dual writes start on April 1 and cutover completes on April 15.

Notice the difference right above: GitHub renders `[!NOTE]` as a styled blue alert banner, while `[!abstract]-` falls back to a standard grey blockquote and shows `[!abstract]-` in plain text.

---

## 3. Docs-as-Code engines

Engineering teams publish documentation portals from Git repositories using static generators such as Docusaurus, MkDocs Material, VitePress, and Astro Starlight. Each tool adds container directives or interactive components on top of Markdown.

### Container admonitions (`:::` and `!!!`)

JavaScript static generators (Docusaurus, VitePress, Starlight) use triple-colon fenced containers (`:::`). Python-based MkDocs Material uses triple-exclamation blocks (`!!!` for static boxes, `???` for collapsible boxes) with 4-space indentation for the body.

**Raw Markdown (Docusaurus / VitePress):**

```markdown
:::tip Production threshold
Keep Redis `maxmemory-policy` set to `volatile-ttl` so non-expiring keys are never evicted.
:::
```

**Raw Markdown (MkDocs Material):**

```markdown
!!! warning "Failover delay"
    Cluster promotion takes 3 to 5 seconds during a primary node restart.
```

**Rendered output:**

- **In Docusaurus / MkDocs Material:** Both render as colored admonition cards with an icon and bold title, styled identically to GitHub's native `[!TIP]` and `[!WARNING]` alerts below:

> [!TIP]
> **Production threshold:** Keep Redis `maxmemory-policy` set to `volatile-ttl` so non-expiring keys are never evicted.

> [!WARNING]
> **Failover delay:** Cluster promotion takes 3 to 5 seconds during a primary node restart.

- **On GitHub:** GitHub treats `:::` and `!!!` as plain text (and turns the 4-space indented line in MkDocs into an indented code block!):

:::tip Production threshold
Keep Redis `maxmemory-policy` set to `volatile-ttl` so non-expiring keys are never evicted.
:::

!!! warning "Failover delay"
    Cluster promotion takes 3 to 5 seconds during a primary node restart.

### MDX and JSX component imports

Docusaurus and Astro Starlight support `.mdx` files, where JavaScript `import` statements and React/Preact components sit beside normal Markdown paragraphs.

**Raw MDX (`install-guide.mdx`):**

````mdx
---
title: Client Installation
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Install the CLI package for your runtime:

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

**Rendered output:**

- **In Docusaurus / Starlight:** Builds interactive `Cargo` and `Homebrew` tabs sharing state across the page.
- **On GitHub:** GitHub parses `.mdx` only as raw code or strips unknown `<Tabs>`/`<TabItem>` tags, printing the `import` statement at the top as plain text. Notice also the blank lines inside `<TabItem>` around the fenced code blocks; MDX requires blank lines whenever Markdown blocks sit inside JSX elements.

### Portability strategies

Mixing proprietary syntax into core engineering documents locks knowledge into one tool. When a team switches from Obsidian to MkDocs or Docusaurus, custom links and containers break.

| Feature | Portable baseline (CommonMark / GFM) | Vendor-specific syntax | Migration impact |
| --- | --- | --- | --- |
| Document metadata | YAML frontmatter on line 1 (`title`, `date`, `tags`) | Custom plugin JSON or inline dataview fields | Low when using standard YAML keys |
| Internal links | Relative Markdown links `[text](./file.md#anchor)` | `[[wikilinks\|alias]]` | High; requires script rewrite outside Obsidian |
| Callouts | GFM `[!NOTE]`, `[!TIP]`, `[!WARNING]` | `:::tip`, `!!! note`, `> [!abstract]-` | Medium; remark/markdown-it plugins can map GFM alerts |
| Interactive widgets | `<details>` / `<summary>` | MDX `<Tabs>` and JSX imports | High; `.mdx` breaks plain CommonMark parsers |

Follow three habits to keep a repository portable:

1. Enable **Use Markdown links** (instead of Wikilinks) in Obsidian under `Settings -> Files and Links` whenever a vault is stored in Git.
2. Keep architecture decisions, runbooks, and API specs in `.md` files using standard GFM and YAML frontmatter, reserving `.mdx` for marketing landing pages or UI-heavy portal guides.
3. Use GFM alerts (`> [!NOTE]`, `> [!WARNING]`) or standard `<details>` disclosures instead of `:::` or `!!!` containers when documents are read directly on GitHub as well as in a docs site.

---

## 4. Mini-Project 5: Portable Architecture Decision Record (ADR)

Turn the raw engineering notes below into a clean, portable Architecture Decision Record (`ADR-014`).

### Raw input

````text
adr 014 - move session storage from postgres to redis
date 2026-03-18
authors: Nadia Kone, Samir Patel
tags: architecture, redis, sessions
slug: /adr/014-redis-session-store
draft: false
status: Accepted

context:
the user_sessions table in postgres hit 42,000 writes/sec during morning login spikes. row lock contention on UPDATE expires_at pushed p99 session lookup latency to 140 ms. read replicas did not help because every authenticated request refreshed the expiry timestamp. see [[postgres-read-replicas#Write amplification|Postgres write load]].

decision:
move ephemeral user session tokens (24h TTL) to a 3-node Redis Cluster with AOF persistence (appendfsync everysec). keep long-lived audit history and refresh-token revocation logs in PostgreSQL. see [[redis-failover-runbook]] for failover procedures.

tradeoffs compared:
1) PostgreSQL (status quo): p99 latency 140 ms, strong ACID durability, easy SQL revocation, high primary write cost.
2) Redis Cluster: p99 latency 1.8 ms, eventual disk persistence (1s window), TTL-based expiry + key deletion for revocation, adds RAM + cluster ops cost (capped at 32 GB, volatile-ttl policy).
3) Stateless JWT: p99 latency < 0.5 ms (local verify), zero storage persistence, hard immediate revocation (needs denylist anyway), lowest server cost.

consequences:
good: p99 session lookup drops from 140 ms to 1.8 ms, cuts 65% of write IOPS on primary postgres.
risks: 32 GB memory ceiling requires volatile-ttl eviction policy; 14-day dual-write migration needed during rollout.
internal tags: #architecture/storage #adr/accepted
````

### Requirements checklist

1. Start the raw solution document on **line 1** with valid YAML frontmatter containing `title`, `date`, `slug`, `draft`, `authors`, `tags`, and `status`.
2. Structure the body into standard ADR sections: Metadata summary / Status, Context, Decision, Trade-offs table (comparing PostgreSQL, Redis Cluster, and Stateless JWT), and Consequences (Positive and Risks).
3. Replace non-portable Obsidian `[[wikilinks]]` and `#tag/subtag` tokens with portable Markdown constructs (relative links or section anchors, and clean metadata or inline code), and include a GFM `[!WARNING]` or `[!NOTE]` alert for the 32 GB / `volatile-ttl` operational guard.
4. Add a concise closing section comparing how the ADR's GFM alert and links translate across **GitHub (GFM)**, **Obsidian**, and **Docusaurus**.

Compare your result with the full walkthrough in [./solution_05.md](./solution_05.md).

---

[<< Day 4](../04_Day_Mermaid_Math_And_HTML/README.md) | [🏠 Home](../README.md) | [Day 6 >>](../06_Day_Linting_Slides_And_Publishing/README.md)
