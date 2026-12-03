**🇬🇧 English** | [🇫🇷 Français](../fr/03_Jour_Tableaux_Et_GFM/README.md)

[<< Day 2](../02_Day_Lists_Links_Images/README.md) | [🏠 Home](../README.md) | [Day 4 >>](../04_Day_Mermaid_Math_And_HTML/README.md)

# Day 3: Tables and GitHub Flavored Markdown (GFM)

**Estimated time:** ~40 min

Plain CommonMark covers paragraphs, headings, lists, links, and code blocks, which leaves out structured data tables, callout boxes, collapsible logs, footnotes, and repository references. GitHub Flavored Markdown (GFM) and GitHub's rendering pipeline add those blocks on top of CommonMark so technical docs stay readable in plain text while formatting cleanly in a browser.

## Learning objectives

- Build pipe tables with column alignment, inline formatting, escaped pipes, and `<br>` line breaks.
- Choose among the five official GitHub alert types without crowding a page.
- Wrap long traces and logs inside `<details>` blocks that render Markdown reliably.
- Write named, multi-line footnotes for benchmarks and citations.
- Format configuration patches with `diff` blocks, emoji shortcodes, and safe GitHub autolinks.

## Pipe tables

A GFM table needs a header row, a separator row made of hyphens, and zero or more data rows. Each cell is separated by a vertical pipe (`|`). Leading and trailing outer pipes are optional in the GFM spec, though keeping them prevents ambiguous parses when rows start with inline formatting or empty cells.

**Raw Markdown:**

```markdown
| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | /v3/accounts | List workspace accounts |
| POST | /v3/tokens | Issue an access token |
```

**Rendered output:**

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | /v3/accounts | List workspace accounts |
| POST | /v3/tokens | Issue an access token |

### Column alignment and inline formatting

Add colons (`:`) to the separator row to align columns: `:---` aligns left (the default), `:---:` centers content, and `---:` aligns right. Right-aligning numbers keeps decimal points and digit widths lined up vertically.

Inside table cells, you can use inline code, bold, italic, and links. Block elements such as headings, fenced code blocks, and lists cannot live inside a pipe table cell.

**Raw Markdown:**

```markdown
| Service | Tier | Latency (ms) | Docs |
| :--- | :---: | ---: | :--- |
| **auth-api** | `core` | 41 | [Spec](https://github.github.com/gfm/) |
| **export-worker** | `async` | 310 | *Internal* |
```

**Rendered output:**

| Service | Tier | Latency (ms) | Docs |
| :--- | :---: | ---: | :--- |
| **auth-api** | `core` | 41 | [Spec](https://github.github.com/gfm/) |
| **export-worker** | `async` | 310 | *Internal* |

### Escaping pipes and adding line breaks

GFM splits table cells on `|` before it parses inline code spans. If you put `` `a | b` `` inside a cell without escaping, the parser splits it into two columns and breaks the row. Escape every literal pipe inside a table cell with a backslash (`\|`), including inside backticks.

Because a newline ends a table row, insert an HTML `<br>` tag when a single cell needs two lines.

**Raw Markdown:**

```markdown
| Query parameter | Accepted syntax | Notes |
| :--- | :--- | :--- |
| `filter` | `role:admin\|owner` | Escaped pipe inside inline code |
| `sort` | `created_at:desc` | Line one.<br>Line two after `<br>`. |
```

**Rendered output:**

| Query parameter | Accepted syntax | Notes |
| :--- | :--- | :--- |
| `filter` | `role:admin\|owner` | Escaped pipe inside inline code |
| `sort` | `created_at:desc` | Line one.<br>Line two after `<br>`. |

### Readable vs. compact source formatting

Pad columns with spaces when a table is small and rarely edited, because humans scanning the raw `.md` file can read the grid immediately. Avoid padding columns in fast-changing tables, because adding one long string forces whitespace edits across every single row in your `git diff`.

**Raw Markdown (compact source for clean diffs):**

```markdown
| Flag | Default | Description |
| --- | --- | --- |
| --strict | false | Fail the build on warning diagnostics |
| --max-concurrency | 16 | Maximum parallel worker threads |
```

**Rendered output:**

| Flag | Default | Description |
| --- | --- | --- |
| --strict | false | Fail the build on warning diagnostics |
| --max-concurrency | 16 | Maximum parallel worker threads |

## GitHub alerts

GitHub converts special blockquotes into colored callout banners. Place the uppercase tag on the first line inside the blockquote (`> [!TYPE]`) and write the body on the following `>` lines.

**Raw Markdown:**

```markdown
> [!NOTE]
> Useful context that readers should know even when skimming.

> [!TIP]
> Optional shortcut or configuration trick that saves time.

> [!IMPORTANT]
> Prerequisite or requirement readers must satisfy to succeed.

> [!WARNING]
> Urgent notice about breaking behavior, deprecation, or downtime.

> [!CAUTION]
> High-risk action that can trigger data loss or security exposure.
```

**Rendered output:**

> [!NOTE]
> Useful context that readers should know even when skimming.

> [!TIP]
> Optional shortcut or configuration trick that saves time.

> [!IMPORTANT]
> Prerequisite or requirement readers must satisfy to succeed.

> [!WARNING]
> Urgent notice about breaking behavior, deprecation, or downtime.

> [!CAUTION]
> High-risk action that can trigger data loss or security exposure.

Use alerts sparingly. If a page contains five stacked banners in one section, readers stop noticing them and treat every warning as background noise.

## Collapsible sections

Long stack traces, sample payloads, and verbose CLI output drown out the main guide when left inline. Wrap them in `<details>` with a `<summary>` label so readers can expand them only when debugging.

Two blank lines are mandatory when you put Markdown syntax (lists, tables, fenced code blocks) inside `<details>`:

1. Leave one blank line immediately after `</summary>`.
2. Leave one blank line immediately before `</details>`.

Without that blank line after `</summary>`, CommonMark keeps parsing the inner block as raw HTML, so backtick fences and Markdown lists print as literal characters.

**Raw Markdown:**

````markdown
<details>
<summary>Inspect sample HTTP 401 failure response</summary>

```json
{
  "error": "invalid_auth_header",
  "status": 401,
  "hint": "Replace X-API-Key with Authorization: Bearer <token>"
}
```

</details>
````

**Rendered output:**

<details>
<summary>Inspect sample HTTP 401 failure response</summary>

```json
{
  "error": "invalid_auth_header",
  "status": 401,
  "hint": "Replace X-API-Key with Authorization: Bearer <token>"
}
```

</details>

Add the `open` attribute (`<details open>`) when a section should start expanded on page load, such as a pre-flight checklist before a destructive command.

**Raw Markdown:**

```markdown
<details open>
<summary>Pre-flight verification checklist</summary>

- Confirm database snapshot completed within the last 15 minutes.
- Verify staging smoke tests pass on release branch.

</details>
```

**Rendered output:**

<details open>
<summary>Pre-flight verification checklist</summary>

- Confirm database snapshot completed within the last 15 minutes.
- Verify staging smoke tests pass on release branch.

</details>

## Footnotes

Footnotes move citations, hardware specs, and side remarks out of dense prose without breaking reading flow. Write an inline marker with `[^id]` and define it with `[^id]:` elsewhere in the document. Named identifiers such as `[^gfm-hw]` are safer than bare numbers like `[^1]`, because inserting a new footnote earlier in the file never forces you to renumber later definitions.

Indent any continuation paragraph inside a footnote definition by four spaces so it stays attached to the same footnote.

**Raw Markdown:**

```markdown
Median latency dropped by 56% under steady load[^gfm-hw].

[^gfm-hw]: Measured on `c6i.2xlarge` instances in `us-east-1` over 5 minutes.

    TLS 1.3 termination ran at the edge load balancer with keep-alive enabled.
```

**Rendered output:**

Median latency dropped by 56% under steady load[^gfm-hw].

[^gfm-hw]: Measured on `c6i.2xlarge` instances in `us-east-1` over 5 minutes.

    TLS 1.3 termination ran at the edge load balancer with keep-alive enabled.

GitHub automatically collects all rendered footnote definitions at the bottom of the page, regardless of where you placed `[^gfm-hw]:` in the Markdown source. Click the superscript number above to jump down to the footnote at the end of this lesson, then click the return arrow to jump back.

## Diff blocks, emoji shortcodes, and GitHub autolinks

### Diff blocks

Use the `diff` language identifier on a fenced code block to highlight removed and added lines in configuration examples and migration guides. Lines starting at column 1 with `-` render in red, `+` render in green, `@@ ... @@` show hunk headers, and `!` marks changed context lines in context-diff style. Never indent `+` or `-` with leading spaces, or the diff lexer treats them as unchanged context.

**Raw Markdown:**

````markdown
```diff
@@ -1,4 +1,5 @@
 server:
-  port: 8080
-  auth_header: X-API-Key
+  port: 8443
+  auth_scheme: Bearer
+  tls_min_version: "1.3"
```
````

**Rendered output:**

```diff
@@ -1,4 +1,5 @@
 server:
-  port: 8080
-  auth_header: X-API-Key
+  port: 8443
+  auth_scheme: Bearer
+  tls_min_version: "1.3"
```

### Emoji shortcodes

GitHub translates colon-delimited shortcodes into standard emojis across repository files, issues, and pull requests. Stick to common status shortcodes such as `:white_check_mark:`, `:warning:`, and `:rocket:` inside status tables and checklists rather than sprinkling them into section headings.

**Raw Markdown:**

```markdown
- :white_check_mark: Schema validation passed
- :warning: Legacy endpoint deprecated on 2026-06-30
- :rocket: Release candidate tagged
```

**Rendered output:**

- :white_check_mark: Schema validation passed
- :warning: Legacy endpoint deprecated on 2026-06-30
- :rocket: Release candidate tagged

Standard CommonMark parsers outside GitHub do not expand `:shortcode:` syntax, so use raw UTF-8 emoji characters when targeting static site generators like Hugo or MkDocs without plugins.

### GitHub autolinks and references

GFM automatically turns bare `https://` URLs and email addresses into links. When rendered inside a GitHub repository, GitHub also converts issue numbers, user handles, and commit SHAs into links to the matching repository objects. Keep example references inside code blocks or escaped in documentation examples so you do not create accidental links or notify unrelated GitHub accounts.

**Raw Markdown (autolink URL vs. reference syntax shown in code):**

```markdown
Bare GFM autolink: https://commonmark.org

Repository references (active inside GitHub issues, PRs, and repo docs):
- Issue or PR: `#123` or `owner/repo#123`
- User mention: `@octocat`
- Commit SHA (7+ hex chars): `9fceb02` or `owner/repo@9fceb02`
```

**Rendered output:**

Bare GFM autolink: https://commonmark.org

Repository references (active inside GitHub issues, PRs, and repo docs):
- Issue or PR: `#123` or `owner/repo#123`
- User mention: `@octocat`
- Commit SHA (7+ hex chars): `9fceb02` or `owner/repo@9fceb02`

## Mini-project 3: API v2 -> v3 migration notes and benchmarks

Clean up the unformatted migration notes below into a readable release note using Day 3 syntax.

````text
API v2 -> v3 Migration Notes & Benchmarks
Last updated: 2026-04-15

BREAKING CHANGE: Starting 2026-07-01, API v2 stops accepting the X-API-Key header and returns HTTP 401. All production clients must migrate to Authorization: Bearer <token> before 2026-06-30.

Tip: Enable exponential retry backoff on 429 and 503 responses before switching traffic so transient bursts during cutover do not drop requests.

Endpoint mapping and latency comparison:
- GET /v2/users -> GET /v3/accounts | Status: Ready | Old p95: 142 ms | New p95: 68 ms | Notes: Filter syntax supports OR pipes such as ?filter=role:admin|owner
- POST /v2/sessions -> POST /v3/tokens | Status: Ready | Old p95: 95 ms | New p95: 41 ms | Notes: Returns short-lived JWT + refresh token
- GET /v2/reports/export -> POST /v3/exports | Status: Deprecated v2 | Old p95: 1840 ms | New p95: 310 ms | Notes: Returns HTTP 202 Accepted; poll Location header for download URL

Benchmark footnote info: Benchmarks ran on c6i.2xlarge workers (8 vCPU, 16 GiB RAM, us-east-1) using wrk2 at 500 concurrent connections for 5 minutes. Edge TLS 1.3 termination remained active for both v2 and v3 runs.

Client config update:
Remove base_url: https://api.example.com/v2 and auth_header: X-API-Key, change timeout_ms from 5000 to 2500, and add base_url: https://api.example.com/v3, auth_scheme: Bearer, and retry_backoff: exponential.

Sample v2 failure log (collapse this):
HTTP/1.1 401 Unauthorized
Date: Wed, 01 Jul 2026 00:00:04 GMT
Content-Type: application/json
X-Request-Id: req_94f18c2e

{
  "error": "legacy_auth_removed",
  "message": "X-API-Key is no longer accepted after 2026-06-30",
  "docs_url": "https://api.example.com/docs/v3/auth"
}
````

### Requirements checklist

- [ ] Add a GitHub `> [!CAUTION]` (or `> [!WARNING]`) alert for the breaking `X-API-Key` cutoff and a `> [!TIP]` alert for retry backoff.
- [ ] Build a pipe table mapping endpoints, status (`:white_check_mark:` / `:warning:`), old/new p95 latency right-aligned (`---:`), and notes with the literal pipe escaped (`\|`) and `<br>` where helpful.
- [ ] Attach a named, multi-line footnote (`[^bench]`) to the latency header or metrics text describing the `c6i.2xlarge` hardware and TLS setup.
- [ ] Format the client configuration patch in a ` ```diff ` block.
- [ ] Wrap the raw HTTP 401 trace inside a collapsed `<details>` block with blank lines after `</summary>` and before `</details>`.

Compare your result with the reference solution: [./solution_03.md](./solution_03.md).

---

[<< Day 2](../02_Day_Lists_Links_Images/README.md) | [🏠 Home](../README.md) | [Day 4 >>](../04_Day_Mermaid_Math_And_HTML/README.md)
