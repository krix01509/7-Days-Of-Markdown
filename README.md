<div align="center">

![7 Days of Markdown](./assets/banner.svg)

**🇬🇧 English** | [🇫🇷 Français](./fr/README.md)

[![Course: 7 Days](https://img.shields.io/badge/Course-7_Days-38bdf8?style=flat-square)](#7-day-curriculum)
[![Languages: EN / FR](https://img.shields.io/badge/Languages-EN_%2F_FR-818cf8?style=flat-square)](./fr/README.md)
[![Spec: CommonMark + GFM](https://img.shields.io/badge/Spec-CommonMark_%2B_GFM-34d399?style=flat-square)](./CHEATSHEET.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-475569?style=flat-square)](./LICENSE)
[![Markdown Mastered](./assets/badge-sample.svg)](./CHEATSHEET.md)

Seven practical lessons for writing technical documentation, knowledge bases, slide decks, and open-source project docs in Markdown.

[Quick Reference Cheatsheet](./CHEATSHEET.md) · [Curriculum](#7-day-curriculum) · [How to Use](#how-to-use-this-course)

</div>

## Why 7 days (and not 30)?

Learning Python takes 30 days because you have to work through types, loops, classes, error handling, and the standard library. CommonMark has a small syntax surface: you can read the core formatting rules in an afternoon, so stretching Markdown across 30 lessons would only pad the schedule with filler.

Seven 35 to 45 minute sessions cover the Markdown stack used in software repositories today. Day 1 teaches all core text formatting and code blocks together. Days 2 through 4 cover lists, linking, GitHub Flavored Markdown, Mermaid diagrams, LaTeX math, and targeted HTML fallbacks. Days 5 and 6 move into note-taking and publishing workflows: YAML frontmatter, Obsidian knowledge bases, Docs-as-Code generators, `markdownlint` checks, Marp slide decks, and Pandoc builds. Day 7 brings those pieces together in a complete open-source repository documentation suite.

## 7-day curriculum

| Day | Topic | Key skills covered | Mini-project | Solution |
| :--- | :--- | :--- | :--- | :--- |
| Day 1 | [Day 1: Text Essentials & Code Blocks](./01_Day_Text_Essentials/README.md) | ATX and Setext headings, emphasis, blockquotes, inline and fenced code, escaping | Format a raw CLI release note dump into structured Markdown | [Solution 01](./01_Day_Text_Essentials/solution_01.md) |
| Day 2 | [Day 2: Lists, Links & Images](./02_Day_Lists_Links_Images/README.md) | Ordered and nested lists, task checkboxes, reference links, anchors, relative images | Organize raw project notes into an onboarding checklist with local assets | [Solution 02](./02_Day_Lists_Links_Images/solution_02.md) |
| Day 3 | [Day 3: Tables & GitHub Flavored Markdown](./03_Day_Tables_And_GFM/README.md) | Table alignment, 5 GFM alerts, `<details>` toggles, footnotes, `diff` blocks | Turn messy PR notes into a release post with alerts and a diff | [Solution 03](./03_Day_Tables_And_GFM/solution_03.md) |
| Day 4 | [Day 4: Mermaid, LaTeX Math & Pragmatic HTML](./04_Day_Mermaid_Math_And_HTML/README.md) | Flowcharts, sequence and state diagrams, inline/block math, `<kbd>`, `<picture>`, `<table>` | Convert plain architecture notes and formulas into visual technical docs | [Solution 04](./04_Day_Mermaid_Math_And_HTML/solution_04.md) |
| Day 5 | [Day 5: YAML Frontmatter, PKM & Docs-as-Code](./05_Day_Frontmatter_PKM_And_DocsAsCode/README.md) | YAML metadata, Obsidian `[[wikilinks]]` and callouts, MkDocs/Docusaurus ADRs | Rewrite raw meeting scratch notes into a portable frontmatter ADR | [Solution 05](./05_Day_Frontmatter_PKM_And_DocsAsCode/solution_05.md) |
| Day 6 | [Day 6: Linting, Marp Slides & Pandoc Publishing](./06_Day_Linting_Slides_And_Publishing/README.md) | `markdownlint` rules, semantic line breaks, Marp decks, Pandoc PDF/DOCX exports | Clean up a lint-broken draft into semantic lines and a Marp deck | [Solution 06](./06_Day_Linting_Slides_And_Publishing/solution_06.md) |
| Day 7 | [Day 7: Capstone — Open-Source Documentation](./07_Day_Capstone_OpenSource_Docs/README.md) | Project `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, release checklists | Assemble a complete open-source documentation suite from raw project notes | [Solution 07](./07_Day_Capstone_OpenSource_Docs/solution_07.md) |

## How to use this course

![Docs-as-Code workflow from .md source to linter and output targets](./assets/markdown-workflow.svg)

Every lesson shows raw Markdown code blocks right next to their live rendered output, followed by a hands-on mini-project with raw unformatted text and a separate reference solution.

### Option A: Read and inspect directly on GitHub

Open any day's `README.md` in your browser. GitHub renders CommonMark, GFM tables, alerts, Mermaid diagrams, and LaTeX math natively, so you can compare source syntax against live output with zero local setup. Draft your solution to the mini-project in a scratch buffer or issue preview before opening `solution_0X.md`.

### Option B: Fork or clone locally

Clone the repository if you want to edit exercises in VS Code or Obsidian and run CLI tools locally:

```bash
git clone https://github.com/krix01509/7-Days-Of-Markdown.git
cd 7-Days-Of-Markdown
```

Copy the raw text from a day's mini-project into a local scratch `.md` file, open side-by-side preview in VS Code (`Ctrl+Shift+V` on Linux/Windows or `Cmd+Shift+V` on macOS), and compare your markup against the matching `solution_0X.md`.

## Optional local tools

Days 1 through 4 need only a browser or any text editor. Later lessons introduce free command-line and desktop tools you can install as needed:

- VS Code (built-in Markdown preview, Mermaid and `markdownlint` extensions)
- Obsidian (optional for Day 5 PKM `[[wikilinks]]` and graph exercises)
- Node.js + `markdownlint-cli2` and `@marp-team/marp-cli` (Day 6 linting and slide exports)
- Pandoc (Day 6 conversion to HTML, PDF, DOCX, and EPUB)

## Repository layout

```text
7-Days-Of-Markdown/
├── README.md                              # English course hub
├── CHEATSHEET.md                          # English syntax reference
├── LICENSE                                # MIT License
├── assets/                                # Shared SVG diagrams and badges
├── 01_Day_Text_Essentials/                # Day 1 lesson + solution_01.md
├── ...
├── 07_Day_Capstone_OpenSource_Docs/       # Day 7 capstone + solution_07.md
└── fr/                                    # Complete French edition
    ├── README.md                          # French course hub
    ├── CHEATSHEET.md                      # French syntax reference
    ├── 01_Jour_Essentiel_Du_Texte/        # Jour 1 + solution_01.md
    └── ...
```

## Quick reference

Keep [CHEATSHEET.md](./CHEATSHEET.md) bookmarked for daily syntax lookup across CommonMark, GFM extensions, Mermaid, LaTeX, frontmatter, `markdownlint`, Marp, and Pandoc. The French edition lives at [fr/CHEATSHEET.md](./fr/CHEATSHEET.md).

This course is open source under the [MIT License](./LICENSE).
