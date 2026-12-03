**🇬🇧 English** | [🇫🇷 Français](../fr/03_Jour_Tableaux_Et_GFM/solution_03.md)

[<< Back to Day 3 Lesson](./README.md) | [🏠 Home](../README.md) | [Day 4 >>](../04_Day_Mermaid_Math_And_HTML/README.md)

# Solution 03: API v2 -> v3 migration notes and benchmarks

## Part 1: Rendered target document

### API v2 -> v3 migration notes and benchmarks

**Last updated:** 2026-04-15

> [!CAUTION]
> Starting **2026-07-01**, API v2 rejects the `X-API-Key` header with `HTTP 401 Unauthorized`. Update all production clients to send `Authorization: Bearer <token>` before **2026-06-30**.

> [!TIP]
> Enable exponential retry backoff on `429` and `503` responses before shifting traffic so brief bursts during cutover do not drop requests.

#### Endpoint mapping and p95 latency

Measured p95 latency and migration status across each v2 and v3 endpoint[^bench]:

| v2 Endpoint | v3 Endpoint | Status | v2 p95 (ms) | v3 p95 (ms) | Migration notes |
| :--- | :--- | :---: | ---: | ---: | :--- |
| `GET /v2/users` | `GET /v3/accounts` | :white_check_mark: Ready | 142 | 68 | Supports OR pipes in filters:<br>`?filter=role:admin\|owner` |
| `POST /v2/sessions` | `POST /v3/tokens` | :white_check_mark: Ready | 95 | 41 | Returns short-lived JWT<br>and refresh token |
| `GET /v2/reports/export` | `POST /v3/exports` | :warning: v2 Deprecated | 1840 | 310 | Returns `202 Accepted`;<br>poll `Location` for file URL |

[^bench]: Measured with `wrk2` on `c6i.2xlarge` workers (`8 vCPU`, `16 GiB RAM`, `us-east-1`) at 500 concurrent connections for 5 minutes.

    Edge TLS 1.3 termination remained active during both v2 and v3 benchmark runs.

#### Client configuration patch

Update client environment configs to point to v3 and switch authentication schemes:

```diff
@@ -1,4 +1,5 @@
-base_url: https://api.example.com/v2
-auth_header: X-API-Key
-timeout_ms: 5000
+base_url: https://api.example.com/v3
+auth_scheme: Bearer
+timeout_ms: 2500
+retry_backoff: exponential
```

#### Troubleshooting

<details>
<summary>Sample HTTP 401 response from an unmigrated v2 client</summary>

```http
HTTP/1.1 401 Unauthorized
Date: Wed, 01 Jul 2026 00:00:04 GMT
Content-Type: application/json
X-Request-Id: req_94f18c2e

{
  "error": "legacy_auth_removed",
  "message": "X-API-Key is no longer accepted after 2026-06-30",
  "docs_url": "https://api.example.com/docs/v3/auth"
}
```

</details>

## Part 2: Complete raw Markdown source

````markdown
# API v2 -> v3 migration notes and benchmarks

**Last updated:** 2026-04-15

> [!CAUTION]
> Starting **2026-07-01**, API v2 rejects the `X-API-Key` header with `HTTP 401 Unauthorized`. Update all production clients to send `Authorization: Bearer <token>` before **2026-06-30**.

> [!TIP]
> Enable exponential retry backoff on `429` and `503` responses before shifting traffic so brief bursts during cutover do not drop requests.

## Endpoint mapping and p95 latency

Measured p95 latency and migration status across each v2 and v3 endpoint[^bench]:

| v2 Endpoint | v3 Endpoint | Status | v2 p95 (ms) | v3 p95 (ms) | Migration notes |
| :--- | :--- | :---: | ---: | ---: | :--- |
| `GET /v2/users` | `GET /v3/accounts` | :white_check_mark: Ready | 142 | 68 | Supports OR pipes in filters:<br>`?filter=role:admin\|owner` |
| `POST /v2/sessions` | `POST /v3/tokens` | :white_check_mark: Ready | 95 | 41 | Returns short-lived JWT<br>and refresh token |
| `GET /v2/reports/export` | `POST /v3/exports` | :warning: v2 Deprecated | 1840 | 310 | Returns `202 Accepted`;<br>poll `Location` for file URL |

[^bench]: Measured with `wrk2` on `c6i.2xlarge` workers (`8 vCPU`, `16 GiB RAM`, `us-east-1`) at 500 concurrent connections for 5 minutes.

    Edge TLS 1.3 termination remained active during both v2 and v3 benchmark runs.

## Client configuration patch

Update client environment configs to point to v3 and switch authentication schemes:

```diff
@@ -1,4 +1,5 @@
-base_url: https://api.example.com/v2
-auth_header: X-API-Key
-timeout_ms: 5000
+base_url: https://api.example.com/v3
+auth_scheme: Bearer
+timeout_ms: 2500
+retry_backoff: exponential
```

## Troubleshooting

<details>
<summary>Sample HTTP 401 response from an unmigrated v2 client</summary>

```http
HTTP/1.1 401 Unauthorized
Date: Wed, 01 Jul 2026 00:00:04 GMT
Content-Type: application/json
X-Request-Id: req_94f18c2e

{
  "error": "legacy_auth_removed",
  "message": "X-API-Key is no longer accepted after 2026-06-30",
  "docs_url": "https://api.example.com/docs/v3/auth"
}
```

</details>
````

## Part 3: Engineering takeaways

1. Right-aligning numeric columns (`---:`) lines up `142` above `68` and `1840` above `310` along the right edge, while left-aligning endpoint paths and centering short statuses keeps metric columns visually distinct from text columns.
2. Escaping the literal pipe in `` `?filter=role:admin\|owner` `` keeps the filter syntax inside one cell because GFM splits rows on unescaped `|` characters before parsing inline backticks.
3. Separating `> [!CAUTION]` from `> [!TIP]` assigns clear severity: the hard `2026-07-01` auth cutoff causes production failures if missed, whereas exponential backoff is an operational safeguard during cutover.
4. Putting the `c6i.2xlarge` and TLS 1.3 methodology into a named multi-line footnote (`[^bench]`) preserves reproducible benchmark details without bloating table cells.
5. Wrapping the 12-line HTTP 401 response inside `<details>` with blank lines after `</summary>` and before `</details>` hides troubleshooting noise by default while keeping the nested `http` fence highlighted.

---

[<< Back to Day 3 Lesson](./README.md) | [🏠 Home](../README.md) | [Day 4 >>](../04_Day_Mermaid_Math_And_HTML/README.md)
