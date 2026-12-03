**🇬🇧 English** | [🇫🇷 Français](../fr/02_Jour_Listes_Liens_Et_Images/solution_02.md)

[<< Back to Day 2 Lesson](./README.md) | [🏠 Home](../README.md) | [Day 3 >>](../03_Day_Tables_And_GFM/README.md)

---

# Day 2 Solution: Developer Onboarding Checklist and Architecture Links

## Part 1: Rendered Document

---

# Developer Onboarding Guide

[![markdown: mastered](../assets/badge-sample.svg)](../README.md "Return to Course Home")

## Contents

- [Onboarding Checklist](#onboarding-checklist)
- [Local Setup Steps](#local-setup-steps)
- [Architecture Overview](#architecture-overview)
- [Repository Documentation](#repository-documentation)
- [External References](#external-references)

## Onboarding Checklist

- [x] Request access to the GitHub organization
- [x] Clone the `7-Days-Of-Markdown` repository
- [ ] Configure local Markdown linter
- [ ] Verify SVG preview in your editor

## Local Setup Steps

1. Verify your Node.js installation and clone the project.

   - Git 2.40 or newer avoids path issues on Linux and macOS.

2. Install `markdownlint-cli2` globally and run a first check on Day 1.

   ```bash
   npm install -g markdownlint-cli2
   markdownlint-cli2 "01_Day_Text_Essentials/*.md"
   ```

   > Run the check from the repository root so relative paths resolve consistently.

3. Review open tasks in the checklist before opening your pull request.

## Architecture Overview

Our docs-as-code pipeline turns plain `.md` files into web pages, slides, and PDFs.

![Docs-as-Code workflow: .md Source passes through Parser / Linter (CommonMark, GFM, markdownlint, Pandoc) into Outputs (GitHub, Web Docs, Marp Slides, PDF)](../assets/markdown-workflow.svg)

## Repository Documentation

- [Course Home](../README.md)
- [Day 1: Text Essentials and Code Blocks](../01_Day_Text_Essentials/README.md)
- [Day 2: Lists, Links, Anchors, and Images](./README.md)
- [Day 3: Tables and GFM](../03_Day_Tables_And_GFM/README.md)
- [Project License](../LICENSE)

## External References

Formatting rules follow the [CommonMark Specification][commonmark] and the [GitHub Flavored Markdown Spec][gfm], enforced locally with [markdownlint][linter].

Send onboarding questions to <onboarding@example.com> or browse the syntax overview at <https://commonmark.org>.

[commonmark]: https://spec.commonmark.org/ "CommonMark Specification"
[gfm]: https://github.github.com/gfm/ "GitHub Flavored Markdown Specification"
[linter]: https://github.com/DavidAnson/markdownlint "markdownlint rule reference"

---

## Part 2: Complete Raw Markdown Source

````markdown
# Developer Onboarding Guide

[![markdown: mastered](../assets/badge-sample.svg)](../README.md "Return to Course Home")

## Contents

- [Onboarding Checklist](#onboarding-checklist)
- [Local Setup Steps](#local-setup-steps)
- [Architecture Overview](#architecture-overview)
- [Repository Documentation](#repository-documentation)
- [External References](#external-references)

## Onboarding Checklist

- [x] Request access to the GitHub organization
- [x] Clone the `7-Days-Of-Markdown` repository
- [ ] Configure local Markdown linter
- [ ] Verify SVG preview in your editor

## Local Setup Steps

1. Verify your Node.js installation and clone the project.

   - Git 2.40 or newer avoids path issues on Linux and macOS.

2. Install `markdownlint-cli2` globally and run a first check on Day 1.

   ```bash
   npm install -g markdownlint-cli2
   markdownlint-cli2 "01_Day_Text_Essentials/*.md"
   ```

   > Run the check from the repository root so relative paths resolve consistently.

3. Review open tasks in the checklist before opening your pull request.

## Architecture Overview

Our docs-as-code pipeline turns plain `.md` files into web pages, slides, and PDFs.

![Docs-as-Code workflow: .md Source passes through Parser / Linter (CommonMark, GFM, markdownlint, Pandoc) into Outputs (GitHub, Web Docs, Marp Slides, PDF)](../assets/markdown-workflow.svg)

## Repository Documentation

- [Course Home](../README.md)
- [Day 1: Text Essentials and Code Blocks](../01_Day_Text_Essentials/README.md)
- [Day 2: Lists, Links, Anchors, and Images](./README.md)
- [Day 3: Tables and GFM](../03_Day_Tables_And_GFM/README.md)
- [Project License](../LICENSE)

## External References

Formatting rules follow the [CommonMark Specification][commonmark] and the [GitHub Flavored Markdown Spec][gfm], enforced locally with [markdownlint][linter].

Send onboarding questions to <onboarding@example.com> or browse the syntax overview at <https://commonmark.org>.

[commonmark]: https://spec.commonmark.org/ "CommonMark Specification"
[gfm]: https://github.github.com/gfm/ "GitHub Flavored Markdown Specification"
[linter]: https://github.com/DavidAnson/markdownlint "markdownlint rule reference"
````

## Part 3: Engineering Takeaways

- Indenting the nested bullet, `bash` fenced code block, and blockquote by three spaces aligns them under the text column of `1. ` and `2. `, so step 3 stays numbered `3.` instead of splitting into a new list.
- Using relative repository paths (`../README.md`, `./README.md`, `../LICENSE`, `../assets/...`) keeps links and diagrams working across branches, pull requests, forks, and local clones.
- Grouping external specifications as reference-style links (`[CommonMark Specification][commonmark]`) keeps sentences readable in plain text editors and avoids repeating URLs across paragraphs.
- Wrapping `![markdown: mastered](../assets/badge-sample.svg)` inside `[...](../README.md)` produces a clickable status badge without mixing raw HTML `<a>` and `<img>` tags.
- Writing specific `alt` text on `markdown-workflow.svg` communicates the three stages of the pipeline to screen readers and acts as a readable fallback if an image fails to load.

---

[<< Back to Day 2 Lesson](./README.md) | [🏠 Home](../README.md) | [Day 3 >>](../03_Day_Tables_And_GFM/README.md)
