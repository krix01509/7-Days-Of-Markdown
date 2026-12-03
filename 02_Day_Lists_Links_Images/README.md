**🇬🇧 English** | [🇫🇷 Français](../fr/02_Jour_Listes_Liens_Et_Images/README.md)

[<< Day 1](../01_Day_Text_Essentials/README.md) | [🏠 Home](../README.md) | [Day 3 >>](../03_Day_Tables_And_GFM/README.md)

---

# Day 2: Lists, Links, Anchors, and Images

Estimated time: ~35 min

By the end of this lesson, you will be able to:

- Build unordered, ordered, nested, and multi-block lists without breaking item numbering.
- Create GitHub Flavored Markdown (GFM) task lists for issue tracking and onboarding checklists.
- Write inline links, relative repository links, internal heading anchors, reference-style links, and autolinks.
- Embed local images with descriptive `alt` text and wrap badges inside clickable links.

---

## 1. Unordered and Ordered Lists

### Unordered lists

Start lines with `-`, `*`, or `+` followed by a space to create a bulleted list. Pick `-` and stick to it across your repository: using `-` prevents visual confusion with `*italic*` markers and avoids `markdownlint` warnings about inconsistent list markers.

Markdown source:

```markdown
- Read the project README
- Configure environment variables
- Run the test suite
```

Rendered output:

- Read the project README
- Configure environment variables
- Run the test suite

### Ordered lists and custom start numbers

Use `1.`, `2.`, `3.` for sequential steps. CommonMark also accepts `1.` on every line and numbers them automatically during rendering. Writing `1.` on every item keeps Git diffs small when you insert or reorder steps in long runbooks, while explicit numbers (`1.`, `2.`, `3.`) make short lists easier to scan in raw `.md` files.

Starting a list with a number other than `1` (such as `3.`) starts the rendered counter at that value.

Markdown source:

```markdown
Auto-numbered steps:

1. Clone the repository
1. Install dependencies
1. Start the local server

Continuing from step 3:

3. Run database migrations
4. Seed test fixtures
5. Open the admin dashboard
```

Rendered output:

Auto-numbered steps:

1. Clone the repository
1. Install dependencies
1. Start the local server

Continuing from step 3:

3. Run database migrations
4. Seed test fixtures
5. Open the admin dashboard

## 2. Nested Lists and Blocks Inside Lists

To nest a child list, paragraph, blockquote, or fenced code block inside a parent item, indent the child content to match the starting column of the parent item's text:

- For `- item`, the marker `- ` is 2 characters wide, so indent 2 spaces.
- For `1. item`, the marker `1. ` is 3 characters wide, so indent 3 spaces (4 spaces for `10. item`).

If you forget to indent a fenced code block inside a numbered list, CommonMark closes the list and restarts the next `1.` back at `1`.

Broken numbering (unindented block breaks the list):

````markdown
1. Install the CLI package.

```bash
pip install md-toolkit
```

1. Verify the installed version.
````

Rendered output:

1. Install the CLI package.

```bash
pip install md-toolkit
```

1. Verify the installed version.

Working numbering (3-space indent keeps the paragraph, fenced block, and quote inside step 1):

````markdown
1. Install the CLI package.

   ```bash
   pip install md-toolkit
   ```

   > Python 3.10 or newer must be active in your shell.

   - Works on Linux and macOS
   - Supports virtual environments

1. Verify the installed version.
````

Rendered output:

1. Install the CLI package.

   ```bash
   pip install md-toolkit
   ```

   > Python 3.10 or newer must be active in your shell.

   - Works on Linux and macOS
   - Supports virtual environments

1. Verify the installed version.

## 3. Task Lists

GitHub Flavored Markdown turns `- [ ]` and `- [x]` into checkboxes. Leave a space inside `[ ]` for open items and a lowercase `x` inside `[x]` for completed items, followed by a space before the label.

In GitHub Issues and Pull Requests, these checkboxes are interactive: clicking a box updates the underlying Markdown file and refreshes the repository's task completion counter.

Markdown source:

```markdown
- [x] Fork the repository
- [x] Install Node.js 20 and `markdownlint-cli2`
  - [x] Verify `node --version`
  - [ ] Add pre-commit hook
- [ ] Open a pull request for Day 2 exercises
```

Rendered output:

- [x] Fork the repository
- [x] Install Node.js 20 and `markdownlint-cli2`
  - [x] Verify `node --version`
  - [ ] Add pre-commit hook
- [ ] Open a pull request for Day 2 exercises

## 4. Links and Internal Anchors

### Inline links and relative repository links

An inline link uses `[label](url "optional title")`. Write specific labels that explain where the link goes instead of generic `"click here"` text, and add a short quoted title only when a hover tooltip adds useful context.

Inside a repository, use relative paths (`./file.md`, `../folder/README.md`) instead of full `https://github.com/...` URLs. Relative links continue to work across branches, forks, and offline clones.

Markdown source:

```markdown
Read the [CommonMark Specification](https://spec.commonmark.org/ "Official CommonMark spec").

Review [Day 1: Text Essentials](../01_Day_Text_Essentials/README.md) or check [the Day 2 solution](./solution_02.md).
```

Rendered output:

Read the [CommonMark Specification](https://spec.commonmark.org/ "Official CommonMark spec").

Review [Day 1: Text Essentials](../01_Day_Text_Essentials/README.md) or check [the Day 2 solution](./solution_02.md).

### Internal heading anchors

Every heading in GitHub Flavored Markdown gets an automatic `#anchor` ID generated from its text using four rules:

1. Convert all letters to lowercase.
2. Replace each space with a single hyphen `-`.
3. Remove punctuation except hyphens (`-`) and underscores (`_`). Because spaces stay as hyphens, a heading like `Tables & GFM` becomes `#tables--gfm` (two hyphens where `&` sat between two spaces).
4. Append `-1`, `-2`, and so on to duplicate headings in the same document (`#overview`, `#overview-1`).

Examples of heading-to-slug conversions:

```text
## Quick Setup                -> #quick-setup
## API v2: Auth (Linux)       -> #api-v2-auth-linux
## Tables & GFM               -> #tables--gfm
## snake_case_config          -> #snake_case_config
```

Live anchor links pointing to headings in this lesson:

```markdown
Jump directly to [Task Lists](#3-task-lists), inspect [Images and Clickable Badges](#5-images-and-clickable-badges), or return to [the top of Day 2](#day-2-lists-links-anchors-and-images).
```

Rendered output:

Jump directly to [Task Lists](#3-task-lists), inspect [Images and Clickable Badges](#5-images-and-clickable-badges), or return to [the top of Day 2](#day-2-lists-links-anchors-and-images).

### Reference-style links

Reference links move long URLs out of paragraphs into a grouped index at the bottom of a section or file. Use `[label][id]` in the body text (or `[label][]` when the label itself is the ID) and define `[id]: url "optional title"` below.

Markdown source:

```markdown
Validate your files against the [GFM Spec][gfm] and enforce style checks with [markdownlint][].

[gfm]: https://github.github.com/gfm/ "GitHub Flavored Markdown Spec"
[markdownlint]: https://github.com/DavidAnson/markdownlint
```

Rendered output:

Validate your files against the [GFM Spec][gfm] and enforce style checks with [markdownlint][].

[gfm]: https://github.github.com/gfm/ "GitHub Flavored Markdown Spec"
[markdownlint]: https://github.com/DavidAnson/markdownlint

### Autolinks

Wrap bare URLs and email addresses in angle brackets (`<...>`) when you want them displayed verbatim as clickable links. Angle brackets ensure consistent parsing across strict CommonMark tools and prevent a trailing period from getting pulled into the URL.

Markdown source:

```markdown
Visit <https://commonmark.org> or send corrections to <docs@example.com>.
```

Rendered output:

Visit <https://commonmark.org> or send corrections to <docs@example.com>.

## 5. Images and Clickable Badges

Image syntax adds an exclamation mark `!` before a link: `![alt text](path "optional title")`. Always point to local repository assets with relative paths when possible so diagrams never break when external hosts change.

Write meaningful `alt` text that summarizes what the diagram conveys. Screen readers announce it aloud, and GitHub displays it if the file fails to load.

Markdown source:

```markdown
![Docs-as-Code workflow: .md source passes through CommonMark parser and markdownlint into GitHub, web docs, Marp slides, and PDF outputs](../assets/markdown-workflow.svg)
```

Rendered output:

![Docs-as-Code workflow: .md source passes through CommonMark parser and markdownlint into GitHub, web docs, Marp slides, and PDF outputs](../assets/markdown-workflow.svg)

To make an image or status badge clickable, nest the image syntax inside the label brackets of a standard Markdown link: `[![alt](image-path)](target-url)`.

Markdown source:

```markdown
[![markdown: mastered](../assets/badge-sample.svg)](../README.md "Return to Course Home")
```

Rendered output:

[![markdown: mastered](../assets/badge-sample.svg)](../README.md "Return to Course Home")

## 6. Mini-Project 2: Developer Onboarding Checklist and Architecture Links

Turn these unformatted onboarding notes into a structured repository guide with working checklists, properly nested commands, relative links, an internal Table of Contents, and local diagrams.

````text
Developer Onboarding Guide

[Add clickable badge ../assets/badge-sample.svg linking to ../README.md]

Quick-jump Table of Contents:
- Onboarding Checklist
- Local Setup Steps
- Architecture Overview
- Repository Documentation
- External References

Onboarding Checklist
[done] Request access to the GitHub organization
[done] Clone the 7-Days-Of-Markdown repository
[todo] Configure local Markdown linter
[todo] Verify SVG preview in your editor

Local Setup Steps
Step 1: Verify your Node.js installation and clone the project.
  Note: Git 2.40 or newer avoids path issues on Linux and macOS.
Step 2: Install markdownlint-cli2 globally and run a first check on Day 1.
  Command to run inside step 2:
  npm install -g markdownlint-cli2
  markdownlint-cli2 "01_Day_Text_Essentials/*.md"
  Tip inside step 2: Run the check from the repository root so relative links match.
Step 3: Review open tasks in the checklist before opening your pull request.

Architecture Overview
Our docs-as-code pipeline turns plain .md files into web pages, slides, and PDFs.
[Embed ../assets/markdown-workflow.svg with descriptive alt text]

Repository Documentation
- Course Home -> ../README.md
- Day 1 Lesson -> ../01_Day_Text_Essentials/README.md
- Day 2 Lesson -> ./README.md
- Day 3 Lesson -> ../03_Day_Tables_And_GFM/README.md
- Project License -> ../LICENSE

External References
Use reference-style links in the prose for:
- CommonMark Spec: https://spec.commonmark.org/
- GitHub Flavored Markdown Spec: https://github.github.com/gfm/
- markdownlint: https://github.com/DavidAnson/markdownlint
Questions? Contact onboarding@example.com (autolink) or check https://commonmark.org (autolink).
````

### Requirements

- [ ] Place the clickable `badge-sample.svg` badge directly beneath the H1 title, linking to `../README.md`.
- [ ] Build an internal Table of Contents with `#anchor` links matching every major `##` section heading.
- [ ] Convert the onboarding status items into a GFM task list (`- [x]` and `- [ ]`).
- [ ] Format the setup steps as a continuous ordered list (`1.`, `2.`, `3.`) with a nested bullet, an indented `bash` fenced code block, and an indented blockquote inside step 2 so numbering never resets to `1`.
- [ ] Embed `../assets/markdown-workflow.svg` with specific `alt` text describing the three workflow stages.
- [ ] Use relative repository links for the local course files, reference-style links (`[label][id]`) for the three external specifications, and `<...>` autolinks for the email and bare URL.

Compare your finished document with the reference answer in [./solution_02.md](./solution_02.md).

---

[<< Day 1](../01_Day_Text_Essentials/README.md) | [🏠 Home](../README.md) | [Day 3 >>](../03_Day_Tables_And_GFM/README.md)
