**🇬🇧 English** | [🇫🇷 Français](../fr/07_Jour_Capstone_Documentation_OpenSource/solution_07.md)

[<< Back to Day 7 Lesson](./README.md) | [🏠 Home](../README.md) | [📖 Cheatsheet](../CHEATSHEET.md)

# Solution 07: LogPulse Open-Source Documentation Suite

This capstone delivers all three coordinated files (`README.md`, `CHANGELOG.md`, and `CONTRIBUTING.md`) for **LogPulse**.

> [!NOTE]
> In Part 1 below, asset paths use `../assets/...` and cross-document links point to same-page anchors (`#deliverable-2-changelogmd`, `#deliverable-3-contributingmd`) and `../LICENSE` so every link resolves cleanly inside this repository. Part 2 preserves standalone repository paths (`./CHANGELOG.md`, `./CONTRIBUTING.md`, `./LICENSE`) inside code blocks.

---

## Part 1: Rendered capstone documents

## Deliverable 1 (README.md)

![LogPulse documentation badge](../assets/badge-sample.svg)

# LogPulse

Fast Rust CLI log analyzer and anomaly detector that streams Nginx, JSON, and syslog files at 1.4 GB/s.

![LogPulse Docs-as-Code and CLI pipeline overview](../assets/markdown-workflow.svg)

## Quickstart

```bash
cargo install logpulse
brew install logpulse-cli/tap/logpulse
logpulse tail /var/log/nginx/access.log --window 60s --threshold 3.0
```

## Detection pipeline

```mermaid
flowchart LR
  A["Log File or Stdin"] --> B["SIMD Line Parser"]
  B --> C["Sliding Window Z-Score Engine"]
  C --> D["Terminal Table or Webhook JSON Alert"]
```

LogPulse evaluates each latency sample $x$ against the active window mean $\mu$ and standard deviation $\sigma$:

$$z = \frac{x - \mu}{\sigma}$$

An anomaly fires whenever $|z| \ge \tau$, with default threshold $\tau = 3.0$.

## CLI options

| Flag | Default | Description |
| :--- | :--- | :--- |
| `--window` | `60s` | Sliding window duration for baseline latency |
| `--threshold` | `3.0` | Z-score cutoff before firing an anomaly alert |
| `--format` | `table` | Output mode (`table`, `json`, or `ndjson`) |
| `--webhook` | `none` | Optional HTTP POST endpoint for JSON alerts |
| `--quiet` | `false` | Suppress startup banner and info logs |

> [!WARNING]
> Do not pass bearer tokens inside `--webhook` URLs. Export `WEBHOOK_TOKEN` in the environment so credentials stay out of shell history and process listings.

<details>
<summary>View sample JSON anomaly alert</summary>

```json
{
  "timestamp": "2026-03-18T14:22:09Z",
  "service": "checkout-api",
  "p99_ms": 842,
  "z_score": 4.31,
  "window": "60s"
}
```

</details>

## Project links

- Release history: [CHANGELOG.md](#deliverable-2-changelogmd)
- Developer setup: [CONTRIBUTING.md](#deliverable-3-contributingmd)
- License: [MIT License](../LICENSE)

---

## Deliverable 2 (CHANGELOG.md)

# Changelog

All notable changes to LogPulse follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Support RFC 5424 syslog parser streams.

### Changed

- Lower default `--webhook` retry timeout from 5 seconds to 2 seconds.

## [1.1.0] - 2026-03-15

### Added

- Add `--format ndjson` streaming output mode.
- Add `--quiet` flag to suppress startup banners and info logs.

### Fixed

- Prevent sliding window calculation panic when processing empty trailing lines.

### Security

- Redact `Authorization` headers from webhook debug error logs.

## [1.0.0] - 2026-02-01

### Added

- Initial release with SIMD log parser, table and JSON outputs, and sliding-window z-score anomaly detector.

---

## Deliverable 3 (CONTRIBUTING.md)

# Contributing to LogPulse

Thank you for helping improve LogPulse.
Every pull request runs automated Rust checks and Markdown linting in CI.

## Prerequisites and local setup

Install Rust 1.80+ and Node.js 20+ before building locally.

```bash
git clone <your-fork-url>
cd logpulse
cargo test --all-targets
cargo clippy -- -D warnings
npx markdownlint-cli2 "**/*.md"
```

## Branch and commit workflow

1. Branch from `main` using `feat/<topic>` or `fix/<topic>`.
2. Keep pull requests focused on one bug fix or feature.
3. Wrap documentation prose with Semantic Line Breaks (one sentence per line).
4. Add an entry under `[Unreleased]` in `CHANGELOG.md` whenever you modify a CLI flag or output format.

## Pull request checklist

- [ ] `cargo test --all-targets` passes
- [ ] `cargo clippy -- -D warnings` passes with zero warnings
- [ ] `npx markdownlint-cli2 "**/*.md"` passes
- [ ] `CHANGELOG.md` updated if public behavior changed

---

## Part 2: Complete raw Markdown sources

### Raw Source 1: `README.md`

````markdown
![LogPulse documentation badge](./assets/badge-sample.svg)

# LogPulse

Fast Rust CLI log analyzer and anomaly detector that streams Nginx, JSON, and syslog files at 1.4 GB/s.

![LogPulse Docs-as-Code and CLI pipeline overview](./assets/markdown-workflow.svg)

## Quickstart

```bash
cargo install logpulse
brew install logpulse-cli/tap/logpulse
logpulse tail /var/log/nginx/access.log --window 60s --threshold 3.0
```

## Detection pipeline

```mermaid
flowchart LR
  A["Log File or Stdin"] --> B["SIMD Line Parser"]
  B --> C["Sliding Window Z-Score Engine"]
  C --> D["Terminal Table or Webhook JSON Alert"]
```

LogPulse evaluates each latency sample $x$ against the active window mean $\mu$ and standard deviation $\sigma$:

$$z = \frac{x - \mu}{\sigma}$$

An anomaly fires whenever $|z| \ge \tau$, with default threshold $\tau = 3.0$.

## CLI options

| Flag | Default | Description |
| :--- | :--- | :--- |
| `--window` | `60s` | Sliding window duration for baseline latency |
| `--threshold` | `3.0` | Z-score cutoff before firing an anomaly alert |
| `--format` | `table` | Output mode (`table`, `json`, or `ndjson`) |
| `--webhook` | `none` | Optional HTTP POST endpoint for JSON alerts |
| `--quiet` | `false` | Suppress startup banner and info logs |

> [!WARNING]
> Do not pass bearer tokens inside `--webhook` URLs. Export `WEBHOOK_TOKEN` in the environment so credentials stay out of shell history and process listings.

<details>
<summary>View sample JSON anomaly alert</summary>

```json
{
  "timestamp": "2026-03-18T14:22:09Z",
  "service": "checkout-api",
  "p99_ms": 842,
  "z_score": 4.31,
  "window": "60s"
}
```

</details>

## Project links

- Release history: [CHANGELOG.md](./CHANGELOG.md)
- Developer setup: [CONTRIBUTING.md](./CONTRIBUTING.md)
- License: [MIT License](./LICENSE)
````

### Raw Source 2: `CHANGELOG.md`

````markdown
# Changelog

All notable changes to LogPulse follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Support RFC 5424 syslog parser streams.

### Changed

- Lower default `--webhook` retry timeout from 5 seconds to 2 seconds.

## [1.1.0] - 2026-03-15

### Added

- Add `--format ndjson` streaming output mode.
- Add `--quiet` flag to suppress startup banners and info logs.

### Fixed

- Prevent sliding window calculation panic when processing empty trailing lines.

### Security

- Redact `Authorization` headers from webhook debug error logs.

## [1.0.0] - 2026-02-01

### Added

- Initial release with SIMD log parser, table and JSON outputs, and sliding-window z-score anomaly detector.

[Unreleased]: https://github.com/logpulse-cli/logpulse/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/logpulse-cli/logpulse/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/logpulse-cli/logpulse/releases/tag/v1.0.0
````

### Raw Source 3: `CONTRIBUTING.md`

````markdown
# Contributing to LogPulse

Thank you for helping improve LogPulse.
Every pull request runs automated Rust checks and Markdown linting in CI.

## Prerequisites and local setup

Install Rust 1.80+ and Node.js 20+ before building locally.

```bash
git clone <your-fork-url>
cd logpulse
cargo test --all-targets
cargo clippy -- -D warnings
npx markdownlint-cli2 "**/*.md"
```

## Branch and commit workflow

1. Branch from `main` using `feat/<topic>` or `fix/<topic>`.
2. Keep pull requests focused on one bug fix or feature.
3. Wrap documentation prose with Semantic Line Breaks (one sentence per line).
4. Add an entry under `[Unreleased]` in `CHANGELOG.md` whenever you modify a CLI flag or output format.

## Pull request checklist

- [ ] `cargo test --all-targets` passes
- [ ] `cargo clippy -- -D warnings` passes with zero warnings
- [ ] `npx markdownlint-cli2 "**/*.md"` passes
- [ ] `CHANGELOG.md` updated if public behavior changed
````

---

## Part 3: Engineering takeaways

1. **Structuring the top of `README.md` for five-second evaluation:** Placing the badge, one-sentence summary, and three-line install block ahead of diagrams and flag tables lets readers test the CLI without scrolling.
2. **Pairing Mermaid diagrams with LaTeX math:** Keeping the pipeline diagram (`flowchart LR`) and z-score equation (`$$...$$`) in plain text inside `README.md` lets version control diff architecture and threshold formulas directly alongside code.
3. **Keeping noisy JSON samples inside `<details>`:** Collapsing the sample alert payload preserves scannability on the main page while still offering copy-pasteable schema fields when expanded.
4. **Enforcing `Security` sections in `CHANGELOG.md`:** Separating credential redaction (`1.1.0`) under `### Security` helps operators audit security fixes rapidly without scanning routine feature bullets.
5. **Documenting exact CI commands in `CONTRIBUTING.md`:** Listing `cargo test`, `cargo clippy -- -D warnings`, and `markdownlint-cli2` verbatim cuts first-time PR round-trips caused by environment mismatches.

---

[<< Back to Day 7 Lesson](./README.md) | [🏠 Home](../README.md) | [📖 Cheatsheet](../CHEATSHEET.md)
