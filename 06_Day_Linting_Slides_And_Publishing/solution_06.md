**🇬🇧 English** | [🇫🇷 Français](../fr/06_Jour_Qualite_Slides_Et_Publication/solution_06.md)

[<< Back to Day 6 Lesson](./README.md) | [🏠 Home](../README.md) | [Day 7 >>](../07_Day_Capstone_OpenSource_Docs/README.md)

# Solution 06: Diagnosed Repairs, Marp Deck, and PR Template

## Part A diagnostic: 10 bugs identified

| # | Rule or issue | Defect in raw snippet | Fix applied |
| --- | --- | --- | --- |
| 1 | `MD001` (heading-increment) | `# Edge Proxy Guide` jumps directly to `#### Request Routing` | Changed `####` to `##` |
| 2 | Setext heading trap | `Verify upstream TLS...` immediately followed by `---` becomes an H2 | Added a blank line before `---` |
| 3 | `MD022` (blanks-around-headings) | `## Environment Setup` touches text immediately below without blank lines | Added blank lines above and below every heading |
| 4 | `MD031` (blanks-around-fences) | `Run the health check:` touches opening ` ``` ` and closing ` ``` ` touches prose | Added blank lines before and after every code fence |
| 5 | `MD040` (fenced-code-language) | Bare ` ``` ` lacks a language identifier on the `curl` block | Added `bash` (` ```bash `) |
| 6 | `MD009` (no-trailing-spaces) | Two trailing spaces after `Validate tokens  ` force a mid-sentence `<br>` | Removed trailing spaces and joined the sentence cleanly |
| 7 | Broken `<details>` spacing | `<summary>...</summary>` touches ` ```json ` with no blank line | Inserted blank lines after `</summary>` and before `</details>` |
| 8 | Unescaped `$` math collision | `$12/month ... $48/month` triggers inline LaTeX math parsing on GitHub | Escaped both dollar signs (`\$12` and `\$48`) |
| 9 | Inaccessible anchor text | `[click here](...)` gives screen readers no destination context | Replaced with descriptive link text (`YAML frontmatter delimiter rules`) |
| 10 | `MD045` (no-alt-text) | `![](../assets/markdown-workflow.svg)` omits alternative text | Added descriptive diagram `alt` text |

---

## Part 1: Rendered deliverables

### Deliverable A: Fixed Edge Proxy Guide

# Edge Proxy Guide

## Request Routing

Verify upstream TLS before enabling external traffic.

---

## Environment Setup

Set the listener port in `config.json`.
Validate tokens before reloading workers.

Run the health check:

```bash
curl -s http://localhost:8080/healthz
```

Then inspect the JSON response below.

<details>
<summary>Sample JSON response</summary>

```json
{ "status": "ok", "uptime_sec": 412 }
```

</details>

Plans start at \$12/month and cap at \$48/month under enterprise billing.
See [YAML frontmatter delimiter rules](../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md#1-yaml-frontmatter) for metadata placement.

![Docs-as-Code workflow from .md source through parser and linter to web, slide, and PDF outputs](../assets/markdown-workflow.svg)

### Deliverable B1: 5-slide Marp presentation preview

> **Slide 1 (`_class: lead`, `_paginate: false`):**
>
> # Docs-as-Code Rollout Plan
>
> Unified Markdown Quality and Publishing
>
> *(Speaker note: Introduce why docs drift when separated from code repositories.)*

> **Slide 2:**
>
> ## Why wikis drift
>
> - Unlinted pages break across parsers
> - Wrapped paragraphs create noisy pull request diffs
> - Missing `alt` text blocks accessibility checks

> **Slide 3:**
>
> ## Automated quality gate
>
> - Enforce `.markdownlint.json` on every pull request
> - Write one sentence per line with Semantic Line Breaks
> - Standardize callouts on GFM alerts (`> [!NOTE]`, `> [!WARNING]`)
>
> *(Speaker note: Walk through `.markdownlint.json` rule settings briefly.)*

> **Slide 4:**
>
> ## Multi-target publishing pipeline
>
> - Source of truth stays in plain `.md` files
> - GitHub renders docs and GFM alerts natively
> - Marp builds slide decks and Pandoc exports PDF and HTML manuals

> **Slide 5:**
>
> ## Q2 rollout checklist
>
> - Commit `.markdownlint.json` to the repository root
> - Add `.github/PULL_REQUEST_TEMPLATE.md`
> - Migrate the top 5 incident runbooks into Git
>
> *(Speaker note: Ask each service owner to pick one runbook this sprint.)*

### Deliverable B2: Rendered `PULL_REQUEST_TEMPLATE.md`

## Summary

Describe the changes in this pull request and why they are needed.

## Type of change

- [ ] Documentation update
- [ ] Bug fix
- [ ] New feature

## Verification checklist

- [ ] `markdownlint` passes locally without errors
- [ ] Relative links and section anchors resolve cleanly
- [ ] New images and diagrams include descriptive `alt` text

## Related issues

Closes #

---

## Part 2: Complete raw Markdown sources

### Raw Source A: Fixed Edge Proxy Guide

````markdown
# Edge Proxy Guide

## Request Routing

Verify upstream TLS before enabling external traffic.

---

## Environment Setup

Set the listener port in `config.json`.
Validate tokens before reloading workers.

Run the health check:

```bash
curl -s http://localhost:8080/healthz
```

Then inspect the JSON response below.

<details>
<summary>Sample JSON response</summary>

```json
{ "status": "ok", "uptime_sec": 412 }
```

</details>

Plans start at \$12/month and cap at \$48/month under enterprise billing.
See [YAML frontmatter delimiter rules](../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md#1-yaml-frontmatter) for metadata placement.

![Docs-as-Code workflow from .md source through parser and linter to web, slide, and PDF outputs](../assets/markdown-workflow.svg)
````

### Raw Source B1: 5-slide Marp deck (`rollout-plan.md`)

````markdown
---
marp: true
theme: default
paginate: true
footer: "Docs Engineering • Q2 2026"
---

<!-- _class: lead -->
<!-- _paginate: false -->

# Docs-as-Code Rollout Plan

Unified Markdown Quality and Publishing

<!-- Speaker note: Introduce why docs drift when separated from code repositories. -->

---

## Why wikis drift

- Unlinted pages break across parsers
- Wrapped paragraphs create noisy pull request diffs
- Missing `alt` text blocks accessibility checks

---

## Automated quality gate

- Enforce `.markdownlint.json` on every pull request
- Write one sentence per line with Semantic Line Breaks
- Standardize callouts on GFM alerts (`> [!NOTE]`, `> [!WARNING]`)

<!-- Speaker note: Walk through `.markdownlint.json` rule settings briefly. -->

---

## Multi-target publishing pipeline

- Source of truth stays in plain `.md` files
- GitHub renders docs and GFM alerts natively
- Marp builds slide decks and Pandoc exports PDF and HTML manuals

---

## Q2 rollout checklist

- Commit `.markdownlint.json` to the repository root
- Add `.github/PULL_REQUEST_TEMPLATE.md`
- Migrate the top 5 incident runbooks into Git

<!-- Speaker note: Ask each service owner to pick one runbook this sprint. -->
````

### Raw Source B2: `.github/PULL_REQUEST_TEMPLATE.md`

````markdown
## Summary

Describe the changes in this pull request and why they are needed.

## Type of change

- [ ] Documentation update
- [ ] Bug fix
- [ ] New feature

## Verification checklist

- [ ] `markdownlint` passes locally without errors
- [ ] Relative links and section anchors resolve cleanly
- [ ] New images and diagrams include descriptive `alt` text

## Related issues

Closes #
````

---

## Part 3: Engineering takeaways

1. **Separating Setext lines from section dividers:** Always leave a blank line above `---` in prose documents, or configure `markdownlint` `MD003` (`"style": "atx"`) so headings only use `#` prefixes and `---` can never swallow a preceding sentence into an H2.
2. **Escaping currency `$` pairs in GFM:** GitHub treats two `$` signs on the same line as an inline LaTeX math block unless escaped as `\$` (or formatted as `USD 12`).
3. **Why `<details>` needs internal blank lines:** CommonMark pauses Markdown block parsing inside raw HTML tags until a blank line separates the opening `<summary>` tag from inner fenced code blocks or lists.
4. **Reusing Marp directives cleanly:** Local directives prefixed with an underscore (`_class: lead`, `_paginate: false`) scope layout changes to a single slide without mutating the rest of the presentation.

---

[<< Back to Day 6 Lesson](./README.md) | [🏠 Home](../README.md) | [Day 7 >>](../07_Day_Capstone_OpenSource_Docs/README.md)
