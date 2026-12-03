**🇬🇧 English** | [🇫🇷 Français](../fr/07_Jour_Capstone_Documentation_OpenSource/README.md)

[<< Day 6](../06_Day_Linting_Slides_And_Publishing/README.md) | [🏠 Home](../README.md) | [📖 Cheatsheet](../CHEATSHEET.md)

# Day 7: Capstone on open-source and profile documentation

**Estimated time:** ~45 minutes

## Learning objectives

- Structure a repository `README.md` around the 5-second rule so visitors grasp the project purpose, install steps, and architecture immediately.
- Maintain a machine-readable and human-scannable `CHANGELOG.md` using Keep a Changelog and Semantic Versioning.
- Write a `CONTRIBUTING.md` guide that gives new contributors exact setup commands, style rules, and PR verification steps.
- Build a theme-aware GitHub Profile `README.md` using `<picture>` elements without cluttering the layout with badges.

---

## 1. The 5-second rule for `README.md`

Developers arriving on an open-source repository spend about five seconds deciding whether the tool solves their problem and runs cleanly on their machine. A strong `README.md` answers those questions before asking anyone to read long background prose:

1. Visual identity and status badges at the top.
2. A single-sentence value proposition naming the tool, runtime, and core job.
3. A 3-command Quickstart (install, run, check output).
4. An architecture or dataflow diagram (Mermaid or local SVG).
5. A concise options table with direct links to contributing instructions and the license.

### Raw Markdown (`README.md` skeleton)

````markdown
![Course completion badge](../assets/badge-sample.svg)

# MetricProbe

Lightweight Go CLI that samples HTTP endpoints every second and exports Prometheus latency histograms.

## Quickstart

```bash
go install example.com/metricprobe/cmd/metricprobe@latest
metricprobe watch https://api.example.com/health --interval 5s
metricprobe report --format table
```

## Architecture

```mermaid
flowchart LR
  A["Target URL"] --> B["HTTP Poller"]
  B --> C["Latency Histogram"]
  C --> D["Prometheus / Terminal"]
```

## Options

| Flag | Default | Description |
| --- | --- | --- |
| `--interval` | `1s` | Polling frequency |
| `--format` | `table` | Output format (`table` or `prom`) |

See [Contributing guide](#3-contributingmd) and [MIT License](../LICENSE).
````

### Rendered output

![Course completion badge](../assets/badge-sample.svg)

# MetricProbe

Lightweight Go CLI that samples HTTP endpoints every second and exports Prometheus latency histograms.

## Quickstart

```bash
go install example.com/metricprobe/cmd/metricprobe@latest
metricprobe watch https://api.example.com/health --interval 5s
metricprobe report --format table
```

## Architecture

```mermaid
flowchart LR
  A["Target URL"] --> B["HTTP Poller"]
  B --> C["Latency Histogram"]
  C --> D["Prometheus / Terminal"]
```

## Options

| Flag | Default | Description |
| --- | --- | --- |
| `--interval` | `1s` | Polling frequency |
| `--format` | `table` | Output format (`table` or `prom`) |

See [Contributing guide](#3-contributingmd) and [MIT License](../LICENSE).

---

## 2. `CHANGELOG.md` (Keep a Changelog and SemVer)

Raw `git log` dumps bury breaking changes under typo fixes and dependency bumps. The [Keep a Changelog](https://keepachangelog.com/) convention pairs Semantic Versioning (`MAJOR.MINOR.PATCH`) with an `[Unreleased]` header at the top and six standard change categories: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, and `Security`. Include only the categories that apply to a given release.

### Raw Markdown (`CHANGELOG.md`)

````markdown
# Changelog

All notable changes to this project follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Support `--timeout` override per target URL.

## [1.1.0] - 2026-03-10

### Added

- Export Prometheus histograms on `/metrics`.

### Fixed

- Close idle TLS sockets when polling intervals exceed 60 seconds.

### Security

- Redact `Authorization` headers from debug error traces.

## [1.0.0] - 2026-01-15

### Added

- Initial CLI release with table output and configurable polling interval.

[Unreleased]: https://github.com/org/metricprobe/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/org/metricprobe/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/org/metricprobe/releases/tag/v1.0.0
````

### Rendered output

*(In a live repository, `[Unreleased]` and version headings link directly to Git compare tags defined at the bottom of the file.)*

# Changelog

All notable changes to this project follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Support `--timeout` override per target URL.

## [1.1.0] - 2026-03-10

### Added

- Export Prometheus histograms on `/metrics`.

### Fixed

- Close idle TLS sockets when polling intervals exceed 60 seconds.

### Security

- Redact `Authorization` headers from debug error traces.

## [1.0.0] - 2026-01-15

### Added

- Initial CLI release with table output and configurable polling interval.

---

## 3. `CONTRIBUTING.md`

A practical `CONTRIBUTING.md` replaces vague encouragement with exact prerequisites, local test commands, lint checks, and branch naming conventions. Keep instructions short enough that a contributor finishes reading before opening a terminal.

### Raw Markdown (`CONTRIBUTING.md`)

````markdown
# Contributing

## Local setup

Requires Go 1.23+ and Node 20+ for documentation linting.

```bash
git clone <your-fork-url>
cd metricprobe
go test ./...
npx markdownlint-cli2 "**/*.md"
```

## Pull request workflow

1. Create a branch named `feat/<short-topic>` or `fix/<short-topic>`.
2. Keep commits focused on one logical change.
3. Update `CHANGELOG.md` under `[Unreleased]` when changing public flags or behavior.
4. Confirm tests and `markdownlint` pass before requesting review.
````

### Rendered output

# Contributing

## Local setup

Requires Go 1.23+ and Node 20+ for documentation linting.

```bash
git clone <your-fork-url>
cd metricprobe
go test ./...
npx markdownlint-cli2 "**/*.md"
```

## Pull request workflow

1. Create a branch named `feat/<short-topic>` or `fix/<short-topic>`.
2. Keep commits focused on one logical change.
3. Update `CHANGELOG.md` under `[Unreleased]` when changing public flags or behavior.
4. Confirm tests and `markdownlint` pass before requesting review.

---

## 4. GitHub Profile README (`username/username/README.md`)

Creating a public repository whose name matches your GitHub username activates a profile `README.md` above your pinned repositories. Theme-aware `<picture>` tags swap light and dark SVG banners automatically based on the viewer's GitHub theme, while a compact table lists featured projects cleanly without rows of decorative badges.

### Raw Markdown (`username/README.md`)

````markdown
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/banner.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/markdown-workflow.svg">
  <img alt="Course and workflow header graphic" src="../assets/banner.svg">
</picture>

Systems engineer building CLI observability tools and developer documentation pipelines.

## Featured work

| Project | Focus | Stack |
| --- | --- | --- |
| `metricprobe` | Endpoint latency sampler | Go, Prometheus |
| `doclint-action` | CI check for Markdown links and accessibility | TypeScript, remark |
````

### Rendered output

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/banner.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/markdown-workflow.svg">
  <img alt="Course and workflow header graphic" src="../assets/banner.svg">
</picture>

Systems engineer building CLI observability tools and developer documentation pipelines.

## Featured work

| Project | Focus | Stack |
| --- | --- | --- |
| `metricprobe` | Endpoint latency sampler | Go, Prometheus |
| `doclint-action` | CI check for Markdown links and accessibility | TypeScript, remark |

---

## 5. Mini-Project 7 (Final Capstone): `LogPulse` Open-Source Docs Suite

Use the raw engineering dump below to produce a complete three-file documentation suite (`README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`) for **`LogPulse`**.

### Raw input

````text
Project: LogPulse (`logpulse`)
Tagline: Fast Rust CLI log analyzer and anomaly detector that streams Nginx, JSON, and syslog files at 1.4 GB/s.
License: MIT
Assets available: badge-sample.svg, markdown-workflow.svg

Install & Quickstart:
- cargo install logpulse
- brew install logpulse-cli/tap/logpulse
- logpulse tail /var/log/nginx/access.log --window 60s --threshold 3.0

Pipeline Architecture:
Log File or Stdin -> SIMD Line Parser -> Sliding Window Z-Score Engine -> Terminal Table or Webhook JSON Alert

Anomaly Math Formula:
z = (x - mu) / sigma
Alert triggers whenever |z| >= tau (default tau = 3.0).

CLI Flags:
--window | default: 60s | sliding window duration for baseline latency
--threshold | default: 3.0 | z-score cutoff before firing an anomaly alert
--format | default: table | output mode: table, json, or ndjson
--webhook | default: none | optional HTTP POST endpoint for JSON alerts
--quiet | default: false | suppress startup banner and info logs

Sample JSON Alert Output (put in collapsible <details>):
{"timestamp":"2026-03-18T14:22:09Z","service":"checkout-api","p99_ms":842,"z_score":4.31,"window":"60s"}

Important Ops Note:
Do not embed bearer tokens directly in --webhook URLs; pass WEBHOOK_TOKEN via environment variables so secrets stay out of shell history and process lists.

Git Commit & Release Notes:
- Unreleased: Added Syslog RFC 5424 parser support; Changed default webhook retry timeout from 5s to 2s.
- v1.1.0 (2026-03-15): Added --format ndjson streaming mode and --quiet flag; Fixed sliding window panic on empty lines; Security: redacted Authorization headers from debug error logs.
- v1.0.0 (2026-02-01): Added initial SIMD parser, table/json output, and z-score detector.

Contributor Notes:
- Needs Rust 1.80+ and Node 20+ (for markdownlint-cli2).
- Clone fork, run `cargo test --all-targets`, `cargo clippy -- -D warnings`, and `npx markdownlint-cli2 "**/*.md"`.
- Branch naming: `feat/<topic>` or `fix/<topic>`.
- Use Semantic Line Breaks in all .md edits and update CHANGELOG.md [Unreleased] for any CLI flag change.
````

### Requirements checklist

1. **`README.md`:** Apply the 5-second rule using `badge-sample.svg`, a one-sentence value proposition, 3-command Quickstart, a Mermaid `flowchart LR` pipeline diagram, the LaTeX z-score equation (`$$...$$` and inline `$|z| \ge \tau$`), an aligned CLI flags table, a GFM `[!WARNING]` or `[!IMPORTANT]` security alert for `WEBHOOK_TOKEN`, a `<details>` sample JSON output (with proper blank lines), and links to `CHANGELOG.md`, `CONTRIBUTING.md`, and the MIT license.
2. **`CHANGELOG.md`:** Structure `[Unreleased]`, `[1.1.0] - 2026-03-15`, and `[1.0.0] - 2026-02-01` using Keep a Changelog categories (`Added`, `Changed`, `Fixed`, `Security`).
3. **`CONTRIBUTING.md`:** Provide local setup commands (`cargo test`, `cargo clippy`, `markdownlint-cli2`), branch naming rules, and a PR verification checklist using Semantic Line Breaks.

Review the complete three-file deliverable in [./solution_07.md](./solution_07.md).

---

[<< Day 6](../06_Day_Linting_Slides_And_Publishing/README.md) | [🏠 Home](../README.md) | [📖 Cheatsheet](../CHEATSHEET.md)
