**🇬🇧 English** | [🇫🇷 Français](../fr/06_Jour_Qualite_Slides_Et_Publication/README.md)

[<< Day 5](../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md) | [🏠 Home](../README.md) | [Day 7 >>](../07_Day_Capstone_OpenSource_Docs/README.md)

# Day 6: Quality linting, accessibility, slides, and publishing

**Estimated time:** ~45 minutes

## Learning objectives

- Catch parser ambiguities and keep `git diff` readable using `markdownlint` and Semantic Line Breaks.
- Write accessible Markdown with descriptive link text, meaningful image `alt` attributes, and proper table headers.
- Generate slide decks with Marp, export PDF/DOCX/EPUB/HTML builds with Pandoc, and standardize GitHub PR and issue templates.

---

## 1. Markdown linting and clean Git diffs

CommonMark allows multiple ways to format headings, lists, and code blocks, which causes different parsers (GitHub, Pandoc, MkDocs) to produce inconsistent HTML when spacing is sloppy. Adding `markdownlint` to CI catches silent formatting bugs before merge.

### Heading increment (`MD001`) and blank lines (`MD022`, `MD031`)

Skipping heading levels breaks document outlines for screen readers and table-of-contents generators. Omitting blank lines around headings or fenced code blocks can trigger parser failures in strict CommonMark and Pandoc builds.

**Raw Markdown (broken vs. linted):**

````markdown
<!-- Broken: skips H2, omits blank lines around heading and fence -->
# Worker Service
#### Startup Flags
Set environment variables first:
```bash
export LOG_LEVEL=info
```
Check health status after startup.

<!-- Fixed: proper H1 -> H2 increment, blank lines around headings and fences -->
# Worker Service

## Startup Flags

Set environment variables first:

```bash
export LOG_LEVEL=info
```

Check health status after startup.
````

**Rendered output (fixed):**

# Worker Service

## Startup Flags

Set environment variables first:

```bash
export LOG_LEVEL=info
```

Check health status after startup.

### Trailing spaces (`MD009`) and fenced code languages (`MD040`)

Two invisible trailing spaces at the end of a line create a `<br>` hard break in CommonMark. Leaving a fenced block without a language identifier disables syntax highlighting and hides content type from assistive tools.

**Raw Markdown (annotated with `·` to show trailing spaces):**

````markdown
<!-- Broken: 2 trailing spaces after "workers" + bare code fence -->
Restart workers··
after updating secrets.

```
systemctl restart worker.service
```

<!-- Fixed: no trailing spaces + explicit bash language tag -->
Restart workers after updating secrets.

```bash
systemctl restart worker.service
```
````

**Rendered output (broken vs. fixed):**

Broken:
> Restart workers  
> after updating secrets.

Fixed:
> Restart workers after updating secrets.

```bash
systemctl restart worker.service
```

### Line length (`MD013`) and Semantic Line Breaks

Wrapping prose mechanically at 80 characters causes a single-word edit to reflow an entire paragraph, cluttering pull request diffs. Writing one sentence or logical clause per line (Semantic Line Breaks) keeps rendered HTML identical while isolating every edit to one line in Git.

**Raw Markdown (semantic line breaks):**

```markdown
Redis persists snapshots to disk every second when appendfsync is enabled.
If a primary node fails during a burst, replicas promote within five seconds.
Clients reconnect automatically using exponential backoff.
```

**Rendered output (browser merges single newlines into one clean paragraph):**

Redis persists snapshots to disk every second when appendfsync is enabled.
If a primary node fails during a burst, replicas promote within five seconds.
Clients reconnect automatically using exponential backoff.

**Resulting `git diff` when changing "five" to "three":**

```diff
 Redis persists snapshots to disk every second when appendfsync is enabled.
-If a primary node fails during a burst, replicas promote within five seconds.
+If a primary node fails during a burst, replicas promote within three seconds.
 Clients reconnect automatically using exponential backoff.
```

### Allowed inline HTML (`MD033`)

Strict linting flags raw HTML by default because `<div>` blocks break portability. Allowing a small list of semantic elements (`details`, `summary`, `kbd`, `picture`, `source`) keeps collapsible disclosures and keyboard hints passing CI.

**Raw Markdown:**

```markdown
Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to stop the local server.

<details>
<summary>View default ports</summary>

- HTTP API: `8080`
- Metrics endpoint: `9090`

</details>
```

**Rendered output:**

Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to stop the local server.

<details>
<summary>View default ports</summary>

- HTTP API: `8080`
- Metrics endpoint: `9090`

</details>

### Ready-to-use `.markdownlint.json` configuration

Save this file at the repository root and run `npx markdownlint-cli2 "**/*.md"` locally or in GitHub Actions:

```json
{
  "default": true,
  "MD001": true,
  "MD009": { "br_spaces": 0 },
  "MD013": false,
  "MD022": true,
  "MD031": true,
  "MD033": {
    "allowed_elements": ["details", "summary", "kbd", "picture", "source"]
  },
  "MD040": true
}
```

Disabling `MD013` (or setting a generous ceiling with `code_blocks: false` and `tables: false`) lets authors apply Semantic Line Breaks without fighting false positives on long URLs or sentences. Setting `br_spaces: 0` on `MD009` eliminates accidental trailing whitespace because explicit `<br>` tags or trailing backslashes (`\`) handle intentional line breaks clearly.

---

## 2. Accessibility and clean typography

Screen readers, keyboard navigation tools, and terminal browsers rely on structural Markdown cues that visual readers often skim past.

### Descriptive anchor text

Screen reader users frequently jump through a list of all links on a page. Generic phrases such as "click here" or "read more" strip away where the link leads.

**Raw Markdown:**

```markdown
<!-- Poor accessibility -->
For YAML delimiter rules, [click here](../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md#1-yaml-frontmatter).

<!-- Accessible -->
See [YAML frontmatter delimiter rules](../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md#1-yaml-frontmatter) before adding metadata.
```

**Rendered output:**

See [YAML frontmatter delimiter rules](../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md#1-yaml-frontmatter) before adding metadata.

### Mandatory `alt` attributes on images (`MD045`)

Every informative image or diagram needs descriptive `alt` text inside the square brackets (`![description](path)`). Purely decorative icons can use `alt=""` (`![](path)`), though documentation diagrams should always summarize what the image shows.

**Raw Markdown:**

```markdown
![Docs-as-Code workflow from .md source through parser and linter to web, slide, and PDF outputs](../assets/markdown-workflow.svg)
```

**Rendered output:**

![Docs-as-Code workflow from .md source through parser and linter to web, slide, and PDF outputs](../assets/markdown-workflow.svg)

### Meaningful table headers

Markdown tables require a header row above the delimiter row (`| --- |`). Leaving header cells blank hides column context when assistive technology reads each data cell.

**Raw Markdown:**

```markdown
| Rule ID | Purpose | Recommended setting |
| --- | --- | --- |
| `MD001` | Prevent skipped heading levels | Enabled |
| `MD040` | Require fenced code language | Enabled |
```

**Rendered output:**

| Rule ID | Purpose | Recommended setting |
| --- | --- | --- |
| `MD001` | Prevent skipped heading levels | Enabled |
| `MD040` | Require fenced code language | Enabled |

---

## 3. Publishing pipelines from one `.md` source

A single linted Markdown file can drive presentations, printable manuals, and repository collaboration workflows.

### Slide decks with Marp

Marp converts Markdown files into HTML, PDF, or PowerPoint slide decks. Enabling `marp: true` in YAML frontmatter turns horizontal rules (`---`) into slide boundaries and HTML comments (`<!-- ... -->`) into presenter notes.

**Raw Marp deck (`architecture-talk.md`):**

````markdown
---
marp: true
theme: default
paginate: true
footer: "Platform Engineering • 2026"
---

<!-- _class: lead -->
<!-- _paginate: false -->

# Docs-as-Code in Practice

Shipping reliable engineering documentation from Git

<!-- Speaker note: Open with how stale wikis cost onboarding time. -->

---

## Why lint Markdown in CI?

- Catches broken `<details>` and unclosed code fences before merge
- Keeps pull request diffs clean via Semantic Line Breaks
- Validates relative links and `alt` text automatically

<!-- Speaker note: Show a 1-line git diff example on the next slide. -->
````

**Rendered output preview (two slides generated by `npx @marp-team/marp-cli architecture-talk.md --pdf`):**

> **Slide 1 (Title layout, page number hidden via `_paginate: false`):**
>
> # Docs-as-Code in Practice
>
> Shipping reliable engineering documentation from Git
>
> *(Hidden presenter note: Open with how stale wikis cost onboarding time.)*

> **Slide 2 (Standard layout, footer + page `2`):**
>
> ## Why lint Markdown in CI?
>
> - Catches broken `<details>` and unclosed code fences before merge
> - Keeps pull request diffs clean via Semantic Line Breaks
> - Validates relative links and `alt` text automatically
>
> *(Hidden presenter note: Show a 1-line git diff example on the next slide.)*

### Pandoc CLI exports

Pandoc converts standard Markdown into PDF, Word (`.docx`), EPUB, or standalone HTML from the command line.

**Raw CLI commands:**

```bash
# Export to PDF with an auto-generated table of contents
pandoc architecture-guide.md -o architecture-guide.pdf --pdf-engine=xelatex --toc

# Export to Word using a company style template
pandoc architecture-guide.md -o architecture-guide.docx --reference-doc=corp-template.docx

# Export to EPUB e-book
pandoc architecture-guide.md -o architecture-guide.epub --metadata title="Architecture Guide"

# Export to standalone HTML with TOC and syntax highlighting
pandoc architecture-guide.md -s --toc -o architecture-guide.html
```

**Rendered output behavior:**

Running `--toc` inspects your `H1`/`H2`/`H3` tree (which is why `MD001` matters) and inserts a clickable table of contents at the start of the output PDF or HTML file:

> **Table of Contents (generated by Pandoc `--toc`):**
> 1. Worker Service
>    1.1 Startup Flags
>    1.2 Health Checks

### GitHub pull request and issue templates

GitHub automatically pre-fills pull requests and new issues when templates live in `.github/PULL_REQUEST_TEMPLATE.md` and `.github/ISSUE_TEMPLATE/bug_report.md`. Issue templates use YAML frontmatter to populate labels and titles in the GitHub UI.

**Raw `.github/ISSUE_TEMPLATE/bug_report.md`:**

````markdown
---
name: Bug report
about: Report a reproducible defect or rendering issue
title: "[Bug]: "
labels: bug, triage
assignees: ""
---

## Summary

Describe the unexpected behavior clearly.

## Reproduction steps

1. Run command `...`
2. Observe output

## Environment

- OS:
- CLI version:
````

**Rendered output when a contributor opens a new issue:**

| name | about | title | labels | assignees |
| --- | --- | --- | --- | --- |
| Bug report | Report a reproducible defect or rendering issue | [Bug]:  | bug, triage | |

## Summary

Describe the unexpected behavior clearly.

## Reproduction steps

1. Run command `...`
2. Observe output

## Environment

- OS:
- CLI version:

---

## 4. Mini-Project 6: Diagnostic repair, Marp deck, and PR template

Complete both parts below from the raw input provided.

### Raw input

````text
=== PART A: BROKEN MARKDOWN TO DIAGNOSE AND FIX (10 BUGS) ===
Note: Line 7 below ("Validate tokens  ") intentionally ends with two trailing spaces.

# Edge Proxy Guide
#### Request Routing
Verify upstream TLS before enabling external traffic.
---
## Environment Setup
Set the listener port in config.json.
Validate tokens  
before reloading workers.
Run the health check:
```
curl -s http://localhost:8080/healthz
```
Then inspect the JSON response below.
<details>
<summary>Sample JSON response</summary>
```json
{ "status": "ok", "uptime_sec": 412 }
```
</details>
Plans start at $12/month and cap at $48/month under enterprise billing.
For YAML frontmatter syntax, [click here](../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md#1-yaml-frontmatter).
![](../assets/markdown-workflow.svg)

=== PART B: ROLLOUT NOTES FOR 5-SLIDE MARP DECK + PR TEMPLATE ===
Deck title: Docs-as-Code Rollout Plan
Theme: default, paginate: true, footer: "Docs Engineering • Q2 2026"
Slides needed:
1. Cover slide (lead layout, no page number): Docs-as-Code Rollout Plan, subtitle "Unified Markdown Quality and Publishing"
2. Problem: Unlinted wikis drift from code, broken diffs, missing alt text
3. Quality Gate: markdownlint CI check + Semantic Line Breaks + GFM alerts
4. Multi-Target Output: One .md source -> GitHub + Marp slides + Pandoc PDF/HTML
5. Q2 Rollout Checklist: Enable .markdownlint.json, add PR template, migrate top 5 runbooks (include speaker notes on at least 3 slides)

PR Template needed (.github/PULL_REQUEST_TEMPLATE.md):
Sections for Summary, Type of Change checkboxes (Documentation, Bug fix, Feature), Verification checklist (markdownlint passes, relative links tested, alt text verified), and Related Issue reference.
````

### Requirements checklist

1. **Part A Diagnosis:** Identify and list all **10 distinct bugs** in the broken snippet (`MD001`, Setext heading trap, `MD022`, `MD031`, `MD040`, `MD009` trailing spaces, `<details>` spacing, unescaped `$` math collision, inaccessible link text, missing `alt` text `MD045`).
2. **Part A Repair:** Rewrite the snippet cleanly using Semantic Line Breaks, valid heading hierarchy, escaped currency (`\$12` / `\$48`), descriptive link text, descriptive image `alt` text, and proper blank lines around headings, fences, and `<details>` contents.
3. **Part B Marp Deck:** Produce a complete **5-slide** Marp file (`marp: true`, `paginate: true`, `---` separators, `_class: lead` and `_paginate: false` on slide 1, speaker notes `<!-- ... -->`).
4. **Part B PR Template:** Produce a concise `.github/PULL_REQUEST_TEMPLATE.md` with task lists (`- [ ]`).

Compare your solution with [./solution_06.md](./solution_06.md).

---

[<< Day 5](../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md) | [🏠 Home](../README.md) | [Day 7 >>](../07_Day_Capstone_OpenSource_Docs/README.md)
