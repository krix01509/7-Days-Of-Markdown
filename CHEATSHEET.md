**🇬🇧 English** | [🇫🇷 Français](./fr/CHEATSHEET.md) | [🏠 Back to 7 Days of Markdown](./README.md)

# Markdown Cheatsheet

Single-page syntax reference covering CommonMark, GitHub Flavored Markdown, Mermaid diagrams, LaTeX math, YAML frontmatter, PKM wikilinks, `markdownlint`, Marp slides, and Pandoc builds.

## Contents

- [1. Text Essentials](#1-text-essentials)
- [2. Lists, Checkboxes, Links, and Images](#2-lists-checkboxes-links-and-images)
- [3. Tables and GitHub Flavored Markdown](#3-tables-and-github-flavored-markdown)
- [4. Mermaid, LaTeX Math, and Pragmatic HTML](#4-mermaid-latex-math-and-pragmatic-html)
- [5. YAML Frontmatter and PKM Workflows](#5-yaml-frontmatter-and-pkm-workflows)
- [6. Linting, Semantic Line Breaks, Marp, and Pandoc](#6-linting-semantic-line-breaks-marp-and-pandoc)

## 1. Text Essentials

Full lesson: [Day 1: Text Essentials & Code Blocks](./01_Day_Text_Essentials/README.md)

### Headings and the Setext trap

```markdown
# H1 Document Title
## H2 Major Section
### H3 Subsection
#### H4 Group
##### H5 Minor Heading
###### H6 Smallest Heading
```

CommonMark requires one space between `#` and the heading text. Use only one H1 per file so screen readers and site generators build a valid outline.

Watch out for the Setext heading trap: typing `---` directly under text without a blank line turns that line into an H2 instead of inserting a horizontal rule:

```markdown
Wrong: renders as an H2 heading
---

Right: blank line before the separator renders an <hr>

---
```

You can also use `***` or `___` on their own line for horizontal rules so they never collide with Setext headings or YAML frontmatter.

### Inline formatting and escaping

| Intent | Syntax | Output |
| :--- | :--- | :--- |
| Bold | `**strong text**` | **strong text** |
| Italic | `*emphasized text*` | *emphasized text* |
| Bold and italic | `***both***` | ***both*** |
| Strikethrough (GFM) | `~~deprecated~~` | ~~deprecated~~ |
| Inline code | `` `git status` `` | `git status` |
| Backtick inside inline code | ``` `` `echo hi` `` ``` | `` `echo hi` `` |
| Escaped punctuation | `\*not italic\*` | \*not italic\* |

Escape literal Markdown characters with a leading backslash (`\`) when needed: `\\`, `` \` ``, `\*`, `\_`, `\{`, `\}`, `\[`, `\]`, `\(`, `\)`, `\#`, `\+`, `\-`, `\.`, `\!`, `\|`.

### Paragraphs, line breaks, and blockquotes

Leave one blank line between paragraphs. To force a `<br>` line break inside a paragraph, place a trailing backslash (`\`) at the end of the line (more visible in diffs than two trailing spaces):

```markdown
Line one ends with a backslash.\
Line two stays inside the same paragraph.

> Primary blockquote line.
>
> > Nested blockquote line.
```

### Fenced code blocks

Specify a language identifier after the opening fence for syntax highlighting (`bash`, `python`, `json`, `yaml`, `diff`, `text`). When documenting Markdown that itself contains triple backticks, wrap the outer block in four backticks (` ```` `):

````markdown
```python
def greet(name: str) -> str:
    return f"Hello, {name}"
```
````

## 2. Lists, Checkboxes, Links, and Images

Full lesson: [Day 2: Lists, Links & Images](./02_Day_Lists_Links_Images/README.md)

### Lists and task checkboxes

```markdown
- Unordered item A
- Unordered item B
  - Nested item (indented 2 spaces under `- `)
  - Second nested item
- Multi-paragraph item

  Indent continuation paragraphs to align with the parent text.

1. First ordered step
1. Lazy numbering auto-increments on render
   1. Sub-step aligned under parent text (3 spaces under `1. `)

- [x] Completed GFM task
- [ ] Pending GFM task
```

### Links, reference links, and heading anchors

| Link type | Syntax | Notes |
| :--- | :--- | :--- |
| Inline link | `[Docs](https://commonmark.org "Optional title")` | Keep link text descriptive |
| Reference link | `[Spec][cm-spec]` with `[cm-spec]: https://spec.commonmark.org` | Keeps long URLs out of prose |
| Autolink | `<https://example.com>` or `<ops@example.com>` | Angle brackets force clickable links |
| Heading anchor | `[Section 1](#1-text-essentials)` | Lowercase, strip punctuation, spaces to `-` |
| Relative path | `[Day 1](./01_Day_Text_Essentials/README.md)` | Prefer `./` and `../` inside repos |

GitHub slug rule detail: punctuation such as `&`, `/`, `,`, and `:` gets removed without collapsing adjacent spaces, so a heading like `Tables & GFM` becomes `#tables--gfm` (two hyphens).

### Images and linked images

```markdown
![Diagram alt text](./assets/markdown-workflow.svg "Optional hover title")

[![Status badge](./assets/badge-sample.svg)](./README.md)
```

Always provide meaningful `alt` text for accessibility and fallback display if an asset fails to load.

## 3. Tables and GitHub Flavored Markdown

Full lesson: [Day 3: Tables & GitHub Flavored Markdown](./03_Day_Tables_And_GFM/README.md)

### Tables and column alignment

```markdown
| Left aligned | Center aligned | Right aligned | Escaped pipe |
| :--- | :---: | ---: | :--- |
| `api` | v2.4 | 12 ms | `a \| b` |
| `worker` | v2.4 | 185 ms | `x \| y` |
```

Always escape literal `|` characters inside table cells as `\|`, even inside inline code spans, because GFM splits table columns before parsing backticks.

### GitHub Alerts

GitHub renders five callout types inside blockquotes. Do not place two alerts back-to-back without normal content between them or nest alerts inside alerts.

```markdown
> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
```

### Collapsible sections (`<details>`)

Leave one blank line immediately after `</summary>` and one blank line before `</details>`, otherwise GitHub treats the inner Markdown as plain text:

````markdown
<details>
<summary>Click to inspect the migration script</summary>

```bash
./scripts/migrate.sh --dry-run
```

</details>
````

### Footnotes and `diff` blocks

```markdown
CommonMark standardized Markdown parsing in 2014[^1].

[^1]: See the [CommonMark specification](https://spec.commonmark.org/).
```

Use `diff` fences for code patches where leading `+` and `-` lines highlight additions and removals:

````markdown
```diff
- timeout_ms: 500
+ timeout_ms: 1500
```
````

## 4. Mermaid, LaTeX Math, and Pragmatic HTML

Full lesson: [Day 4: Mermaid, LaTeX Math & Pragmatic HTML](./04_Day_Mermaid_Math_And_HTML/README.md)

### Mermaid quick templates

Quote Mermaid node labels in `["..."]` whenever they contain parentheses, brackets, colons, or slashes, and avoid HTML tags inside labels.

Flowchart:

````markdown
```mermaid
flowchart LR
    A["Client (Browser)"] --> B["API Gateway"]
    B --> C{"Token Valid?"}
    C -->|Yes| D["Service [v2]"]
    C -->|No| E["HTTP 401"]
```
````

Sequence diagram:

````markdown
```mermaid
sequenceDiagram
    participant Client
    participant Auth
    Client->>Auth: POST /oauth/token
    Auth-->>Client: 200 OK (JWT)
```
````

State diagram:

````markdown
```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> InReview : Open PR
    InReview --> Published : Merge
    InReview --> Draft : Request changes
```
````

### LaTeX math

```markdown
Inline math uses single dollar signs with no inner spaces: $O(n \log n)$ and $E = mc^2$.

Block math uses `$$` on separate lines:

$$
\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}
$$

Escape literal currency values when two appear on one line: from \$5 to \$20 per month.
```

### Pragmatic HTML fallbacks

Use plain HTML elements only when Markdown lacks a native equivalent:

```html
Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> to open the command palette.

Water is H<sub>2</sub>O and complexity is O(n<sup>2</sup>).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark-logo.svg">
  <source media="(prefers-color-scheme: light)" srcset="light-logo.svg">
  <img alt="Project logo" src="light-logo.svg" width="240">
</picture>
```

Reach for an HTML `<table>` when a cell requires multiple paragraphs, nested lists, fenced code blocks, or `colspan`/`rowspan`.

## 5. YAML Frontmatter and PKM Workflows

Full lesson: [Day 5: YAML Frontmatter, PKM & Docs-as-Code](./05_Day_Frontmatter_PKM_And_DocsAsCode/README.md)

### YAML frontmatter

Frontmatter must begin on line 1 with `---` and close with `---` (Hugo and Zola also support `+++` for TOML). Quote strings that contain `: ` or `#` so the YAML parser does not split them as mappings or comments.

```yaml
---
title: "ADR-014: Switch Search Index to SQLite FTS5"
date: 2026-12-03
status: accepted
tags:
  - architecture
  - search
draft: false
---
```

### PKM wikilinks and Obsidian callouts

| Construct | Syntax | Purpose |
| :--- | :--- | :--- |
| Wikilink | `[[2026-12-03 Release Notes]]` | Link notes by filename in Obsidian, Logseq, or Foam |
| Aliased wikilink | `[[ADR-014\|Search Index Decision]]` | Custom display label (escape `\|` inside Markdown tables) |
| Section wikilink | `[[Deployment Guide#Rollback]]` | Jump to a specific heading in another note |
| Note or image embed | `![[Architecture Sketch]]` or `![[diagram.png\|480]]` | Transclude content or resize images in Obsidian |
| Foldable callout | `> [!tip]- Expand checklist` | Collapsed by default (`-`) or expanded (`+`) |

When publishing notes to GitHub or static site engines (MkDocs, Docusaurus, Starlight), convert `[[wikilinks]]` to standard relative Markdown links (`[ADR-014](./adr-014.md)`) unless a plugin resolves wikilinks at build time.

## 6. Linting, Semantic Line Breaks, Marp, and Pandoc

Full lesson: [Day 6: Linting, Marp Slides & Pandoc Publishing](./06_Day_Linting_Slides_And_Publishing/README.md)

### Common `markdownlint` rules

| Rule | Meaning | Typical team setting |
| :--- | :--- | :--- |
| `MD013` | Line length (default 80 chars) | Disable (`false`) when using semantic line breaks |
| `MD022` | Blank lines around headings | Keep enabled |
| `MD024` | Duplicate heading text | Set `"siblings_only": true` for changelogs |
| `MD025` | Multiple top-level H1 headings | Keep enabled (one H1 per document) |
| `MD031` | Blank lines around fenced code blocks | Keep enabled |
| `MD032` | Blank lines around lists | Keep enabled |
| `MD033` | Inline HTML elements | Allow `details`, `summary`, `kbd`, `sub`, `sup`, `picture`, `source`, `img`, `div` |
| `MD040` | Fenced code blocks require a language | Keep enabled (use `text` for plain output) |
| `MD041` | First line should be top-level heading | Keep enabled (frontmatter is handled automatically) |

Minimal `.markdownlint.json` configuration:

```json
{
  "default": true,
  "MD013": false,
  "MD024": { "siblings_only": true },
  "MD033": {
    "allowed_elements": ["details", "summary", "kbd", "sub", "sup", "picture", "source", "img", "div", "br"]
  }
}
```

Run checks locally or in CI with `npx markdownlint-cli2 "**/*.md"`.

### Semantic line breaks

Break prose at sentence or clause boundaries so each logical thought occupies its own line. Markdown parsers collapse single line breaks into spaces on render, while `git diff` isolates edits to the exact sentence that changed:

```markdown
Keep one sentence per line inside paragraphs.
When a reviewer asks you to fix sentence two, only line two changes in the diff.
Neighboring lines stay untouched.
```

### Marp slide decks

Enable Marp via YAML frontmatter and split slides with `---`:

```markdown
---
marp: true
theme: default
paginate: true
---

<!-- _class: lead -->

# Architecture Review
Quarterly Docs-as-Code Update

---

## Agenda

- Documentation CI checks
- Diagram maintenance

<!-- Speaker note: keep this slide under two minutes. -->
```

Export slides from the CLI: `npx @marp-team/marp-cli slides.md --pdf -o slides.pdf`.

### Pandoc CLI recipes

```bash
# Standalone HTML page with table of contents
pandoc handbook.md -o handbook.html --standalone --toc

# PDF via Typst (fast, no full TeX Live install required)
pandoc handbook.md -o handbook.pdf --pdf-engine=typst --toc

# Microsoft Word DOCX for external stakeholders
pandoc handbook.md -o handbook.docx --toc

# EPUB e-book with title metadata
pandoc handbook.md -o handbook.epub --metadata title="Engineering Handbook"
```

**🇬🇧 English** | [🇫🇷 Français](./fr/CHEATSHEET.md) | [🏠 Back to 7 Days of Markdown](./README.md)
