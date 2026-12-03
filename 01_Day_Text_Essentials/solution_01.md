**🇬🇧 English** | [🇫🇷 Français](../fr/01_Jour_Essentiel_Du_Texte/solution_01.md)

[<< Back to Day 1 Lesson](./README.md) | [🏠 Home](../README.md) | [Day 2 >>](../02_Day_Lists_Links_Images/README.md)

---

# Day 1 Solution: Post-mortem and CLI Tool v2.0 Announcement

## Part 1: Rendered Document

---

# CLI Tool v2.0 Release and Incident #104 Post-mortem

## Incident Summary

On Tuesday at 14:20 UTC, deploys stalled for 18 minutes after release `1.9.4` shipped.

\#104 was filed when the retry loop consumed all worker threads. No customer data was lost.

---

## Security Warning

> **Action required before upgrading**
>
> Rotate your project API token immediately if you ran `v1.9.4` with `--insecure-skip-verify`. Run `cli-tool auth rotate` before upgrading to `v2.0.0`.
>
> Check your local configuration at `C:\Users\ops\.cli\config.json` or `~/.cli/config.json`.

---

## Deprecated v1 Flags vs. v2 Flags

Old flag ~~`--legacy-token`~~ is removed in `v2.0.0`.

Old flag ~~`--verbose-json`~~ is replaced by `--format json`.

New flag **`--retry-limit`** defaults to `3`.

---

## Python SDK Note

Functions accepting \*args and \*\*kwargs forward options directly to `request_handler(timeout=10)`.

Filter logs with \[staging\] or \[prod\], and never pass `raw_token` inside query strings.

---

## Verification Commands and Payload

Check your installed version and run a dry run:

```bash
cli-tool --version
cli-tool deploy --dry-run --format json
```

Example response payload:

```json
{
  "status": "ok",
  "version": "2.0.0",
  "retries": 3
}
```

Python check:

```python
from cli_tool import Client

client = Client(retry_limit=3)
print(client.health())
```

---

## Part 2: Complete Raw Markdown Source

````markdown
# CLI Tool v2.0 Release and Incident #104 Post-mortem

## Incident Summary

On Tuesday at 14:20 UTC, deploys stalled for 18 minutes after release `1.9.4` shipped.

\#104 was filed when the retry loop consumed all worker threads. No customer data was lost.

---

## Security Warning

> **Action required before upgrading**
>
> Rotate your project API token immediately if you ran `v1.9.4` with `--insecure-skip-verify`. Run `cli-tool auth rotate` before upgrading to `v2.0.0`.
>
> Check your local configuration at `C:\Users\ops\.cli\config.json` or `~/.cli/config.json`.

---

## Deprecated v1 Flags vs. v2 Flags

Old flag ~~`--legacy-token`~~ is removed in `v2.0.0`.

Old flag ~~`--verbose-json`~~ is replaced by `--format json`.

New flag **`--retry-limit`** defaults to `3`.

---

## Python SDK Note

Functions accepting \*args and \*\*kwargs forward options directly to `request_handler(timeout=10)`.

Filter logs with \[staging\] or \[prod\], and never pass `raw_token` inside query strings.

---

## Verification Commands and Payload

Check your installed version and run a dry run:

```bash
cli-tool --version
cli-tool deploy --dry-run --format json
```

Example response payload:

```json
{
  "status": "ok",
  "version": "2.0.0",
  "retries": 3
}
```

Python check:

```python
from cli_tool import Client

client = Client(retry_limit=3)
print(client.health())
```
````

## Part 3: Engineering Takeaways

- Prefixing `#104` with `\` at the beginning of a line stops parsers from treating the issue number as a top-level heading (`<h1>`). Inside the title line, `#104` appears after text, so escaping is unnecessary there.
- Escaping `\*args`, `\*\*kwargs`, and `\[staging\]` prevents two asterisks or square brackets on the same line from forming accidental italics or broken reference links. Inline code works too, and escaping keeps plain prose syntax intact when you prefer normal typography.
- Putting `>` on the blank lines inside the security warning renders a single continuous callout instead of three disconnected boxes. Putting paths like `C:\Users\ops\.cli\config.json` inside inline code avoids escaping every backslash while preserving exact characters for copy-paste.
- Leaving a blank line above every `---` separator avoids the Setext heading trap, keeping the `##` section headings at level 2.
- Tagging fenced code blocks with `bash`, `json`, and `python` gives readers syntax highlighting and allows CI tools to extract or validate snippets by language. Wrapping the entire raw source inside four backticks (` ````markdown `) keeps the inner three-backtick fences from closing the outer block early.

---

[<< Back to Day 1 Lesson](./README.md) | [🏠 Home](../README.md) | [Day 2 >>](../02_Day_Lists_Links_Images/README.md)
