<div align="center">

# Neverwinter Live Parser

**A live combat analytics experience that translates dense Neverwinter combat-log data into signals, summaries, and views players can interpret quickly.**

![Top language](https://img.shields.io/github/languages/top/Nischhalsubba/neverwinter-live-parser?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/Nischhalsubba/neverwinter-live-parser?style=flat-square)
![Repo size](https://img.shields.io/github/repo-size/Nischhalsubba/neverwinter-live-parser?style=flat-square)

[Browse source](https://github.com/Nischhalsubba/neverwinter-live-parser/tree/main) · [Issues](https://github.com/Nischhalsubba/neverwinter-live-parser/issues)

</div>

## Overview

**Neverwinter Live Parser** turns a stream of combat-log events into structured analysis. The design problem is not merely parsing text; it is helping a player understand what matters while events continue to arrive.

| Audience | Focus |
|---|---|
| Players / analysts | Real-time combat signals and readable summaries |
| Developers | File/log ingestion, parsing, aggregation and state updates |
| Designers | High-density live data, filtering, hierarchy and temporal feedback |
| Maintainers | Event formats, regression samples, game versions and calculation assumptions |

<details open>
<summary><strong>🏗️ Interactive live-parser architecture</strong></summary>

```mermaid
flowchart LR
    LOG["Neverwinter combat log"] --> WATCH["Live file / event ingestion"]
    WATCH --> PARSE["Parse events"]
    PARSE --> MODEL["Normalized combat events"]
    MODEL --> AGG["Live aggregation"]
    AGG --> METRICS["Metrics / summaries"]
    METRICS --> UI["Analytics UI"]
    UI --> PLAYER["Player"]
```

</details>

## Live analysis flow

```mermaid
flowchart TD
    START["Start parser"] --> SELECT["Select / detect combat log"] --> WATCH["Watch new events"] --> PARSE["Parse supported lines"] --> UPDATE["Update metrics"] --> DISPLAY["Refresh live views"] --> WATCH
```

## Getting started

The maintained application is in `app/`, not the repository root. Use Windows with Node.js 24 and npm 11; this app uses Electron and is Windows-only.

```bash
git clone https://github.com/Nischhalsubba/neverwinter-live-parser.git
cd neverwinter-live-parser/app
npm ci
npm run dev
```

Run `npm run check` from `app/` to validate changes before submitting them.

## Product & design principles

Live analytics should distinguish current encounters from historical context, tolerate malformed/unknown events, avoid silently dropping important parsing failures, and show data freshness. Keep dense views scannable with stable columns, sensible defaults, keyboard access, readable contrast, and explanations for derived metrics.

## SEO & discoverability

Use accurate terms such as **Neverwinter live parser, Neverwinter combat parser, combat log analysis, DPS analysis, combat analytics, and Neverwinter tools** only where supported by implemented behavior and documented calculations.

## Contribution flow

```mermaid
flowchart LR
    LOGCASE["New log case"] --> PARSER["Update parser"] --> TEST["Regression test"] --> METRIC["Validate calculations"] --> UX["Review live UI impact"] --> DOCS["Document assumptions"] --> PR["Pull request"]
```

## Maintainer review checklist

Before changing critical product behavior or public claims, use the [Combat-log regression matrix](docs/COMBAT_LOG_REGRESSION_MATRIX.md) to record evidence, verification and rollback expectations.

## Troubleshooting and targeted checks

From `app/`, `npm run typecheck` checks renderer and Electron TypeScript, `npm test` runs Vitest, and `npm run build` compiles both application targets. `npm run check` combines all three. `npm run dist:win-portable` and `npm run dist:win-unpacked` package Windows builds; they are separate from ordinary development validation.

For parser regressions, use sanitized log fixtures, identify the relevant game version, and compare parsed event counts and derived metrics with the documented regression matrix. Do not infer calculation correctness from a successful build alone.
