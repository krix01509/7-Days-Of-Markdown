**🇬🇧 English** | [🇫🇷 Français](../fr/04_Jour_Mermaid_Maths_Et_HTML/README.md)

[<< Day 3](../03_Day_Tables_And_GFM/README.md) | [🏠 Home](../README.md) | [Day 5 >>](../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md)

# Day 4: Mermaid diagrams, LaTeX math, and pragmatic HTML

**Estimated time:** ~45 min

Architecture diagrams exported as PNG files go stale as soon as a service name changes, and screenshots cannot be diffed in pull requests. GitHub natively renders Mermaid diagrams, LaTeX math equations, and a safe subset of HTML elements directly from plain Markdown files so visuals stay version-controlled alongside code.

## Learning objectives

- Author flowcharts, sequence diagrams, and state machines in Mermaid without syntax parse errors.
- Write inline and display LaTeX equations while escaping literal dollar signs in prose.
- Use GitHub-sanitized HTML tags (`<kbd>`, `<sub>`, `<sup>`, `<div align="center">`, and `<picture>`) cleanly.
- Understand Shields.io badge URL structure and embed local vector SVG badges.

## Mermaid diagrams

Place diagram definitions inside a fenced code block tagged `mermaid`. GitHub renders the SVG dynamically in both light and dark themes.

### Flowcharts and the label-quoting rule

Use `flowchart LR` for left-to-right pipelines or `flowchart TD` for top-down decision trees. Brackets control node shapes: `[text]` draws a rectangle, `(text)` draws a rounded box, and `{text}` draws a decision diamond.

When a label contains parentheses, colons, brackets, or slashes, wrap the label text inside double quotes (`A["Cache (Redis)"]`). Unquoted parentheses confuse Mermaid's shape parser and break rendering.

**Raw Markdown (`flowchart LR`):**

````markdown
```mermaid
flowchart LR
    Client([API Client]) --> GW["Gateway (Envoy)"]
    GW --> Check{"Valid token?"}
    Check -->|Yes| Cache["Cache (Redis)"]
    Check -->|No| Reject(HTTP 401)
```
````

**Rendered output:**

```mermaid
flowchart LR
    Client([API Client]) --> GW["Gateway (Envoy)"]
    GW --> Check{"Valid token?"}
    Check -->|Yes| Cache["Cache (Redis)"]
    Check -->|No| Reject(HTTP 401)
```

Switching `LR` to `TD` stacks the same nodes vertically, which fits narrow mobile screens or deep branching trees better than wide horizontal graphs.

**Raw Markdown (`flowchart TD`):**

````markdown
```mermaid
flowchart TD
    Req[Incoming request] --> Limit{"Tokens >= 1?"}
    Limit -->|Yes| Allow(Forward to upstream)
    Limit -->|No| Deny(Return HTTP 429)
```
````

**Rendered output:**

```mermaid
flowchart TD
    Req[Incoming request] --> Limit{"Tokens >= 1?"}
    Limit -->|Yes| Allow(Forward to upstream)
    Limit -->|No| Deny(Return HTTP 429)
```

### Sequence diagrams

Sequence diagrams trace request and response ordering across components over time. Declare participants up front when you want short identifiers (`R`) paired with readable display names (`Store (Redis)`). Use `->>` for synchronous calls, `-->>` for dashed return arrows, and `alt` / `else` / `end` for conditional paths.

**Raw Markdown:**

````markdown
```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant R as Store (Redis)
    C->>G: GET /v3/accounts
    G->>R: DECR bucket:client_42
    alt tokens available
        R-->>G: remaining = 9
        G-->>C: 200 OK
    else bucket empty
        R-->>G: remaining = 0
        G-->>C: 429 Too Many Requests
    end
```
````

**Rendered output:**

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant R as Store (Redis)
    C->>G: GET /v3/accounts
    G->>R: DECR bucket:client_42
    alt tokens available
        R-->>G: remaining = 9
        G-->>C: 200 OK
    else bucket empty
        R-->>G: remaining = 0
        G-->>C: 429 Too Many Requests
    end
```

### State diagrams

Use `stateDiagram-v2` to document lifecycle transitions. The `[*]` pseudostate marks both entry into the initial state and exit from terminal states.

**Raw Markdown:**

````markdown
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running : start_job
    Running --> Completed : exit_0
    Running --> Failed : timeout
    Failed --> Idle : retry
    Completed --> [*]
```
````

**Rendered output:**

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running : start_job
    Running --> Completed : exit_0
    Running --> Failed : timeout
    Failed --> Idle : retry
    Completed --> [*]
```

## Mathematical notation with LaTeX and KaTeX

GitHub renders mathematical expressions written in LaTeX syntax via MathJax.

### Inline vs. display equations

Wrap short inline math in single dollar signs (`$...$`) with no whitespace next to the delimiters, because spaces like `$ x $` stop inline math parsing. Place standalone display equations between `$$` lines surrounded by blank lines.

Common LaTeX primitives cover most engineering specs:

- Fractions: `\frac{a}{b}`
- Subscripts and superscripts: `x_i`, `2^{10}`, `R_{max}`
- Greek symbols: `\lambda`, `\sigma`, `\Delta`
- Summations: `\sum_{i=1}^{n} x_i`
- Matrices: `\begin{pmatrix} a & b \\ c & d \end{pmatrix}`

**Raw Markdown:**

```markdown
Binary search runs in $O(\log n)$ time with failure rate $\lambda < 0.01$.

Mean squared error across $n$ samples:

$$
\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2
$$

Rotation matrix by angle $\theta$:

$$
R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}
$$
```

**Rendered output:**

Binary search runs in $O(\log n)$ time with failure rate $\lambda < 0.01$.

Mean squared error across $n$ samples:

$$
\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2
$$

Rotation matrix by angle $\theta$:

$$
R(\theta) = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}
$$

When a display equation contains literal `$` characters or multi-line `\begin{aligned}` blocks, a fenced ```` ```math ```` code block works identically to `$$...$$` without delimiter ambiguity.

### Pitfall: escaping literal dollar signs

Two unescaped `$` signs on the same paragraph turn normal English prose into a broken math span. This breaks currency amounts (`$100 ... $20`) and shell variables (`$HOME ... $PATH`). Escape currency signs with a backslash (`\$100`), and wrap shell variables in inline code backticks (`` `$HOME` ``).

**Raw Markdown:**

```markdown
Broken (unescaped $): The instance costs $100 and snapshots add $20.

Fixed currency: The instance costs \$100 per month and snapshots add \$20 per month.

Fixed shell variables: Append `$HOME/bin` to `$PATH` in your shell profile.
```

**Rendered output:**

Fixed currency: The instance costs \$100 per month and snapshots add \$20 per month.

Fixed shell variables: Append `$HOME/bin` to `$PATH` in your shell profile.

## Pragmatic inline HTML

GitHub passes Markdown output through an HTML sanitizer. It strips `<style>`, `<script>`, `onclick` handlers, and custom CSS `style="..."` attributes for security, while preserving semantic tags and specific layout attributes (`align`, `width`, `height`, `media`, `open`).

### Keyboard keys, subscripts, and superscripts

Use `<kbd>` for shortcut keys and `<sub>` / `<sup>` for chemical formulas, footnote-style indices, or powers of two directly inside HTML tables and prose where LaTeX feels heavy.

**Raw Markdown:**

```markdown
Open the command palette with <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>.

Water (H<sub>2</sub>O) boils at 100 degrees C, and 2<sup>10</sup> equals 1024 bytes.
```

**Rendered output:**

Open the command palette with <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>.

Water (H<sub>2</sub>O) boils at 100 degrees C, and 2<sup>10</sup> equals 1024 bytes.

### Centered header blocks

Because GitHub strips CSS `text-align: center`, `<div align="center">` remains the standard way to center a repository banner, project title, and badge row at the top of a `README.md`. Use HTML tags inside `<div align="center">`, or insert blank lines around any inner Markdown syntax so CommonMark parses it properly.

**Raw Markdown:**

```html
<div align="center">
  <img src="../assets/markdown-workflow.svg" alt="Docs-as-code workflow" width="520">
  <h3>Docs-as-Code Pipeline</h3>
  <img src="../assets/badge-sample.svg" alt="markdown: mastered">
</div>
```

**Rendered output:**

<div align="center">
  <img src="../assets/markdown-workflow.svg" alt="Docs-as-code workflow" width="520">
  <h3>Docs-as-Code Pipeline</h3>
  <img src="../assets/badge-sample.svg" alt="markdown: mastered">
</div>

### Dark and light theme adaptive images

Screenshots with transparent or white backgrounds often vanish or clash in dark mode. Wrap images in `<picture>` with `<source media="(prefers-color-scheme: dark)">` and `<source media="(prefers-color-scheme: light)">` so the browser swaps SVG or PNG assets automatically to match the user's GitHub theme. Store both dark and light files inside `assets/` and point `srcset` at them; the fallback `<img>` serves readers on older clients.

**Raw Markdown:**

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/markdown-workflow.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/markdown-workflow.svg">
  <img alt="Docs-as-Code workflow diagram" src="../assets/markdown-workflow.svg" width="520">
</picture>
```

**Rendered output:**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/markdown-workflow.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/markdown-workflow.svg">
  <img alt="Docs-as-Code workflow diagram" src="../assets/markdown-workflow.svg" width="520">
</picture>

### Badge anatomy and local SVG badges

Dynamic Shields.io badges follow a predictable URL pattern built from label, message, color, and optional query parameters:

```text
https://img.shields.io/badge/<LABEL>-<MESSAGE>-<COLOR>?style=flat-square&logo=github
```

External badge services can rate-limit or drop offline builds, whereas committing a lightweight SVG directly in `assets/` avoids external network dependencies and never rots.

**Raw Markdown:**

```markdown
![markdown: mastered](../assets/badge-sample.svg)
```

**Rendered output:**

![markdown: mastered](../assets/badge-sample.svg)

## Mini-project 4: Token bucket rate limiter technical specification

Turn the raw engineering notes below into a structured technical specification using Mermaid diagrams, LaTeX math, and GitHub-safe HTML.

````text
Token Bucket Rate Limiter Technical Spec
Metadata: service rate-limiter, v2.4 stable, use local badge ../assets/badge-sample.svg and diagram ../assets/markdown-workflow.svg in a centered header.

Request flow:
1. Client sends HTTP request to API Gateway.
2. API Gateway queries Store (Redis) for the client's token bucket.
3. If tokens >= 1, Redis decrements 1 token and returns remaining count; Gateway forwards request to Upstream API and returns 200 OK.
4. Otherwise Redis reports 0 tokens; Gateway blocks the request and returns 429 Too Many Requests with Retry-After header.

Bucket states:
- Starts in Full state (B tokens).
- Consuming a token transitions Full -> Available.
- Consuming the final token (tokens == 0) transitions Available -> Throttled.
- Refill ticks restore Throttled -> Available when tokens >= 1, and refill up to capacity B transitions Available -> Full.

Mathematical model:
- Refill rate: r (tokens/sec), burst capacity: B, elapsed time: delta_t = t_now - t_last.
- Available tokens at time t: T(t) = min(B, T_last + r * (t_now - t_last)).
- Wait duration when bucket is empty: W = (1 - T(t)) / r seconds.

Cost and memory notes:
- Throttling burst traffic adds $0 in upstream compute charges, whereas unthrottled bursts cost $450 per 10 million excess calls.
- Capacity note: 2^16 (65,536) active buckets occupy under 16 MiB in Redis.

Developer CLI shortcuts for local load testing:
- Ctrl + C: stop load generator
- Ctrl + Shift + R: flush Redis rate-limit keys
- Alt + T: toggle verbose request tracing
````

### Requirements checklist

- [ ] Build a centered `<div align="center">` header containing the title, `<picture>` around `../assets/markdown-workflow.svg`, and the local badge `../assets/badge-sample.svg`.
- [ ] Draw a Mermaid `sequenceDiagram` covering `Client`, `Gateway`, `Store (Redis)`, and `Upstream` with an `alt` / `else` branch for `200 OK` vs `429 Too Many Requests`.
- [ ] Draw a Mermaid `stateDiagram-v2` showing transitions across `Full`, `Available`, and `Throttled`.
- [ ] Format the $T(t)$ and $W$ equations with display math (`$$...$$`) and inline LaTeX variables, and escape the literal `$0` and `$450` figures (`\$0`, `\$450`).
- [ ] Render memory powers with `<sup>` (`2<sup>16</sup>`) and developer shortcuts with `<kbd>`.

Compare your result with the reference solution: [./solution_04.md](./solution_04.md).

---

[<< Day 3](../03_Day_Tables_And_GFM/README.md) | [🏠 Home](../README.md) | [Day 5 >>](../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md)
