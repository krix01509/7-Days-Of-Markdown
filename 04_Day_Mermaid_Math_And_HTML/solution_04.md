**🇬🇧 English** | [🇫🇷 Français](../fr/04_Jour_Mermaid_Maths_Et_HTML/solution_04.md)

[<< Back to Day 4 Lesson](./README.md) | [🏠 Home](../README.md) | [Day 5 >>](../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md)

# Solution 04: Token bucket rate limiter specification

## Part 1: Rendered target document

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/markdown-workflow.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/markdown-workflow.svg">
    <img src="../assets/markdown-workflow.svg" alt="Rate limiter architecture diagram" width="540">
  </picture>
  <h3>Token Bucket Rate Limiter: Technical Specification</h3>
  <p>Service: <code>rate-limiter</code> (v2.4 stable)</p>
  <img src="../assets/badge-sample.svg" alt="markdown: mastered">
</div>

#### Request sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant R as Store (Redis)
    participant U as Upstream API
    C->>G: HTTP Request
    G->>R: Check and decrement bucket
    alt tokens >= 1
        R-->>G: Allow (remaining count)
        G->>U: Forward request
        U-->>G: 200 OK
        G-->>C: 200 OK
    else tokens < 1
        R-->>G: Reject (0 remaining)
        G-->>C: 429 Too Many Requests + Retry-After
    end
```

#### Bucket state machine

```mermaid
stateDiagram-v2
    [*] --> Full
    Full --> Available : consume_token
    Available --> Throttled : tokens == 0
    Throttled --> Available : refill_tick (tokens >= 1)
    Available --> Full : refill_to_capacity (B)
```

#### Mathematical model

Let $r$ be the refill rate in tokens per second, $B$ the maximum burst capacity, and $\Delta t = t_{\text{now}} - t_{\text{last}}$ the elapsed time since the previous update.

Available tokens $T(t)$ at timestamp $t$:

$$
T(t) = \min\left(B,\; T_{\text{last}} + r \cdot (t_{\text{now}} - t_{\text{last}})\right)
$$

When $T(t) < 1$, the required wait duration $W$ in seconds before the next token arrives is:

$$
W = \frac{1 - T(t)}{r}
$$

#### Cost impact and memory footprint

Rejecting excess bursts at the gateway edge costs \$0 in upstream compute, while unthrottled traffic spikes add \$450 per 10 million surplus calls. Each bucket key tracks two 64-bit numbers, so 2<sup>16</sup> (65,536) active buckets stay under 16 MiB of Redis memory.

#### Local load-testing shortcuts

| Action | Shortcut |
| :--- | :--- |
| Stop load generator | <kbd>Ctrl</kbd> + <kbd>C</kbd> |
| Flush Redis bucket keys | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> |
| Toggle verbose request trace | <kbd>Alt</kbd> + <kbd>T</kbd> |

## Part 2: Complete raw Markdown source

````markdown
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/markdown-workflow.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/markdown-workflow.svg">
    <img src="../assets/markdown-workflow.svg" alt="Rate limiter architecture diagram" width="540">
  </picture>
  <h1>Token Bucket Rate Limiter: Technical Specification</h1>
  <p>Service: <code>rate-limiter</code> (v2.4 stable)</p>
  <img src="../assets/badge-sample.svg" alt="markdown: mastered">
</div>

## Request sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant R as Store (Redis)
    participant U as Upstream API
    C->>G: HTTP Request
    G->>R: Check and decrement bucket
    alt tokens >= 1
        R-->>G: Allow (remaining count)
        G->>U: Forward request
        U-->>G: 200 OK
        G-->>C: 200 OK
    else tokens < 1
        R-->>G: Reject (0 remaining)
        G-->>C: 429 Too Many Requests + Retry-After
    end
```

## Bucket state machine

```mermaid
stateDiagram-v2
    [*] --> Full
    Full --> Available : consume_token
    Available --> Throttled : tokens == 0
    Throttled --> Available : refill_tick (tokens >= 1)
    Available --> Full : refill_to_capacity (B)
```

## Mathematical model

Let $r$ be the refill rate in tokens per second, $B$ the maximum burst capacity, and $\Delta t = t_{\text{now}} - t_{\text{last}}$ the elapsed time since the previous update.

Available tokens $T(t)$ at timestamp $t$:

$$
T(t) = \min\left(B,\; T_{\text{last}} + r \cdot (t_{\text{now}} - t_{\text{last}})\right)
$$

When $T(t) < 1$, the required wait duration $W$ in seconds before the next token arrives is:

$$
W = \frac{1 - T(t)}{r}
$$

## Cost impact and memory footprint

Rejecting excess bursts at the gateway edge costs \$0 in upstream compute, while unthrottled traffic spikes add \$450 per 10 million surplus calls. Each bucket key tracks two 64-bit numbers, so 2<sup>16</sup> (65,536) active buckets stay under 16 MiB of Redis memory.

## Local load-testing shortcuts

| Action | Shortcut |
| :--- | :--- |
| Stop load generator | <kbd>Ctrl</kbd> + <kbd>C</kbd> |
| Flush Redis bucket keys | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> |
| Toggle verbose request trace | <kbd>Alt</kbd> + <kbd>T</kbd> |
````

## Part 3: Engineering takeaways

1. Pairing `sequenceDiagram` with `stateDiagram-v2` splits network choreography from lifecycle rules: the sequence diagram isolates `alt` / `else` response paths between Redis and Upstream, while the state diagram pins down when `Full`, `Available`, and `Throttled` switch.
2. Putting `Store (Redis)` behind a `participant R as Store (Redis)` alias keeps arrow declarations short (`G->>R`) and avoids Mermaid flowchart node-shape collisions around parentheses.
3. Escaping `\$0` and `\$450` prevents KaTeX from treating the span between the two dollar figures as inline math, while keeping true equations (`T(t)` and `W`) in `$$...$$` display blocks surrounded by blank lines.
4. Writing HTML tags inside `<div align="center">` along with `<picture>`, `width`, and `<kbd>` stays completely inside GitHub's sanitizer allowlist without requiring external stylesheets or JavaScript.

---

[<< Back to Day 4 Lesson](./README.md) | [🏠 Home](../README.md) | [Day 5 >>](../05_Day_Frontmatter_PKM_And_DocsAsCode/README.md)
