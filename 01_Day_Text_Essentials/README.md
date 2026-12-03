**🇬🇧 English** | [🇫🇷 Français](../fr/01_Jour_Essentiel_Du_Texte/README.md)

[🏠 Home](../README.md) | [Day 2 >>](../02_Day_Lists_Links_Images/README.md)

---

# Day 1: Text Essentials and Code Blocks

Estimated time: ~35 min

By the end of this lesson, you will be able to:

- Structure a document with valid ATX headings without skipping levels.
- Control paragraph spacing and hard line breaks without breaking narrow screens.
- Format emphasis, multi-paragraph blockquotes, and horizontal dividers while avoiding the Setext heading trap.
- Write inline code spans, multi-language fenced code blocks, nested code fences, and escaped punctuation.

---

## 1. Headings

Markdown supports six heading levels, written with one to six `#` characters followed by a space (ATX style). Without the space, `#Title` stays plain text in CommonMark and GitHub Flavored Markdown (GFM).

Use one `#` heading for the document title, then step down one level at a time (`##`, then `###`). Jumping straight from `##` to `####` just to shrink font size breaks screen reader navigation and automatic table-of-contents generators.

Markdown source:

```markdown
# Sample H1: Project Title
## Sample H2: Architecture
### Sample H3: Storage Engine
#### Sample H4: Cache Layer
##### Sample H5: Eviction Policy
###### Sample H6: Internal Note
```

Rendered output:

# Sample H1: Project Title
## Sample H2: Architecture
### Sample H3: Storage Engine
#### Sample H4: Cache Layer
##### Sample H5: Eviction Policy
###### Sample H6: Internal Note

### ATX vs. Setext headings

An older syntax called Setext uses `===` on the next line for H1 and `---` for H2. Most engineering teams avoid Setext because it stops at H2, forces manual underline edits when titles change, and causes accidental headings when someone places `---` directly under text.

Markdown source:

```markdown
Setext Level 1 Heading
======================

Setext Level 2 Heading
----------------------
```

Rendered output:

Setext Level 1 Heading
======================

Setext Level 2 Heading
----------------------

## 2. Paragraphs and Line Breaks

A blank line separates paragraphs. Pressing Enter once inside a paragraph creates a soft line break, which parsers join with a single space in the rendered output.

When you genuinely need a line break inside the same block (such as an address or a short metadata line), place a backslash `\` at the end of the line, add two trailing spaces, or insert `<br>`. The backslash `\` is easiest to see in diffs and survives editors configured to strip trailing whitespace on save.

Markdown source:

```markdown
First paragraph line one
continues on the same line when rendered.

Second paragraph starts after a blank line.

Suite 400\
42 Market Street\
San Francisco, CA

Line with HTML break<br>moves immediately below.
```

Rendered output:

First paragraph line one
continues on the same line when rendered.

Second paragraph starts after a blank line.

Suite 400\
42 Market Street\
San Francisco, CA

Line with HTML break<br>moves immediately below.

Do not force line breaks at 80 columns in ordinary prose. Forced breaks stay fixed on phones and narrow panes, producing jagged half-lines across the screen.

## 3. Emphasis and Text Styling

Markdown gives you `*` or `_` for italics, `**` or `__` for bold, and `***` for both combined. GitHub Flavored Markdown adds `~~` for strikethrough.

CommonMark parsers follow a strict intraword rule: asterisks emphasize text inside a word (`un*believ*able`), whereas underscores stay literal inside words so identifiers like `max_retry_count` do not turn half-italic. Using `*` and `**` by default keeps your styling consistent across every context.

Markdown source:

```markdown
*italic with asterisks* or _italic with underscores_

**bold text** or __bold underscores__

***bold and italic*** or **_mixed markers_**

~~deprecated flag~~

Intraword behavior: un*believ*able vs. max_retry_count
```

Rendered output:

*italic with asterisks* or _italic with underscores_

**bold text** or __bold underscores__

***bold and italic*** or **_mixed markers_**

~~deprecated flag~~

Intraword behavior: un*believ*able vs. max_retry_count

## 4. Blockquotes

Prefix lines with `>` to quote external text or mark migration warnings.

If a quote spans multiple paragraphs, put `>` on the blank line between them. Leaving a completely empty line splits the quote into two separate boxes. You can also nest quotes with `>>` and place headings, bold text, and inline code inside any quote block.

Markdown source:

```markdown
> Single-paragraph quote explaining a design decision.

> ### Security notice
>
> Rotate your **API token** before running `cli-tool init`.
>
> > Nested quote from the upstream vendor advisory.
```

Rendered output:

> Single-paragraph quote explaining a design decision.

> ### Security notice
>
> Rotate your **API token** before running `cli-tool init`.
>
> > Nested quote from the upstream vendor advisory.

Compare that unified notice against what happens when you forget `>` on the separator line:

Markdown source:

```markdown
> First paragraph of a quote.

> Second paragraph becomes a separate box.
```

Rendered output:

> First paragraph of a quote.

> Second paragraph becomes a separate box.

## 5. Horizontal Rules and the Setext Trap

Three or more hyphens (`---`), asterisks (`***`), or underscores (`___`) on a standalone line render a horizontal divider. Pick `---` consistently across your repository so diffs stay uniform.

Always leave a blank line above `---`. Placing `---` directly under a line of text triggers the Setext H2 rule instead of drawing a divider.

Markdown source:

```markdown
Text above a proper divider needs a blank line.

---

Status Report
---
```

Rendered output:

Text above a proper divider needs a blank line.

---

Status Report
---

Notice how `Status Report` turned into a large H2 heading instead of staying plain text above a rule. Adding one blank line before `---` fixes it immediately.

## 6. Code: Inline Spans and Fenced Blocks

### Inline code

Wrap commands, variable names, and file paths in single backticks (`` ` ``). When the code snippet itself contains a literal backtick, wrap it in double backticks (`` `` ``) with a single padding space at each end (CommonMark strips one leading and one trailing space automatically).

Markdown source:

```markdown
Run `git status` before committing changes to `config.json`.

Escape one backtick like this: `` ` ``

Show a Markdown inline span literally: `` `npm test` ``
```

Rendered output:

Run `git status` before committing changes to `config.json`.

Escape one backtick like this: `` ` ``

Show a Markdown inline span literally: `` `npm test` ``

### Fenced code blocks

Wrap multi-line code in triple backticks (` ``` `). Adding a language identifier right after the opening fence enables syntax highlighting and tells linters what language is inside. Tildes (`~~~`) work identically if a team prefers them.

Markdown source:

````markdown
```bash
export APP_ENV="production"
./bin/migrate --dry-run
```

```python
def retry_delay(attempt: int) -> float:
    return min(30.0, 0.5 * (2 ** attempt))
```

```json
{
  "service": "billing-api",
  "timeoutMs": 2500,
  "retries": 3
}
```

```sql
SELECT id, status, created_at
FROM deployments
WHERE status = 'failed'
ORDER BY created_at DESC;
```
````

Rendered output:

```bash
export APP_ENV="production"
./bin/migrate --dry-run
```

```python
def retry_delay(attempt: int) -> float:
    return min(30.0, 0.5 * (2 ** attempt))
```

```json
{
  "service": "billing-api",
  "timeoutMs": 2500,
  "retries": 3
}
```

```sql
SELECT id, status, created_at
FROM deployments
WHERE status = 'failed'
ORDER BY created_at DESC;
```

### Nesting fenced code blocks

When documenting Markdown itself, a three-backtick inner fence would prematurely close a three-backtick outer block. Wrap the outer block in four backticks (` ```` `), or five backticks (` ````` `) if the inside snippet already uses four.

Markdown source:

`````markdown
````markdown
```bash
pytest -q
```
````
`````

Rendered output:

````markdown
```bash
pytest -q
```
````

## 7. Escaping Special Characters

Prefix any ASCII punctuation mark with a backslash `\` to print it literally instead of triggering Markdown formatting. Escaping matters most when a line begins with `#104` or `1.` or when prose mentions Python's `*args` and `**kwargs`, because two asterisks in one paragraph otherwise turn the middle words italic.

Inside inline code spans or fenced code blocks, backslashes are literal and do not escape anything.

Markdown source:

```markdown
\#104 caused the retry worker outage.

Forward positional and keyword arguments via \*args and \*\*kwargs.

Match literal brackets like \[staging\] or escape a Windows path C:\\logs\\app.log.

Display literal backticks outside code: \`not code\`.

Inside code spans, backslashes stay literal: `\*args`
```

Rendered output:

\#104 caused the retry worker outage.

Forward positional and keyword arguments via \*args and \*\*kwargs.

Match literal brackets like \[staging\] or escape a Windows path C:\\logs\\app.log.

Display literal backticks outside code: \`not code\`.

Inside code spans, backslashes stay literal: `\*args`

## 8. Mini-Project 1: Post-mortem and CLI Tool v2.0 Announcement

An on-call engineer pasted raw release notes and incident facts into a chat thread. Turn this unformatted text into a clean Markdown document ready for a GitHub release page.

````text
CLI Tool v2.0 Release and Incident #104 Post-mortem

Incident Summary
On Tuesday at 14:20 UTC, deploys stalled for 18 minutes after release 1.9.4 shipped.
#104 was filed when the retry loop consumed all worker threads.
No customer data was lost.

Security Warning
Rotate your project API token immediately if you ran v1.9.4 with --insecure-skip-verify.
Run cli-tool auth rotate before upgrading.
Check your local config at C:\Users\ops\.cli\config.json or ~/.cli/config.json.

Deprecated v1 Flags vs v2 Flags
Old flag --legacy-token is removed (removed in v2.0).
Old flag --verbose-json is replaced by --format json.
New flag --retry-limit defaults to 3.

Python SDK Note
Functions using *args and **kwargs pass options through to request_handler(timeout=10).
Filter logs with [staging] or [prod], and never pass raw_token inside query strings.

Verification Commands and Payload
Check your installed version and run a dry run:
cli-tool --version
cli-tool deploy --dry-run --format json

Example response payload:
{"status": "ok", "version": "2.0.0", "retries": 3}

Python check:
from cli_tool import Client
client = Client(retry_limit=3)
print(client.health())
````

### Requirements

- [ ] Use one `#` H1 heading for the title and `##` headings for major sections without skipping levels.
- [ ] Format the security warning as a single multi-paragraph blockquote (`>`) containing bold emphasis and inline code for commands and file paths.
- [ ] Mark removed or replaced v1 flags with `~~strikethrough~~` and wrap the v2 replacements in inline code.
- [ ] Wrap the shell commands, JSON payload, and Python snippet in fenced code blocks with `bash`, `json`, and `python` language tags.
- [ ] Escape `#104` at the start of its line, `*args` and `**kwargs` in prose, and literal brackets around `[staging]` and `[prod]`.
- [ ] Add `---` dividers between major sections with a blank line above each divider so none of the headings or paragraphs trigger Setext formatting.

Compare your work with the reference answer in [./solution_01.md](./solution_01.md).

---

[🏠 Home](../README.md) | [Day 2 >>](../02_Day_Lists_Links_Images/README.md)
