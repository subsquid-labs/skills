# Squid SDK Agent Skills

Skills for AI coding agents working with the [Squid SDK](https://docs.sqd.dev) - a production-grade blockchain indexing framework.

## Installation

```bash
npx skills add subsquid-labs/skills/squid-sdk/migrate-to-portal
npx skills add subsquid-labs/skills/squid-sdk/squid-perf
```

To install every SQD skill, including these two nested ones, use `npx skills add subsquid-labs/skills --all --full-depth` (see the [root README](../README.md#installation)).

## Skills

### migrate-to-portal

Migrates an existing Squid SDK indexer — EVM, Solana, Substrate, or Tron — off the v2 archive gateway (**hard shutdown January 10, 2027 at 12:00 UTC** for both SQD Cloud and self-hosted squids, even with a gateway API key; see [retirement announcement](https://docs.sqd.dev/announcements/v2-gateway-retirement)) and onto SQD Portal. `SKILL.md` holds the shared workflow (pre-flight audit, hot-block support for EVM/Solana, verification, deployment) and routes to one reference per chain:

- **EVM:** migrating from `@subsquid/evm-processor` to `@subsquid/evm-stream` / `@subsquid/batch-processor` (or `@subsquid/squid-sdk` `0.9.x` fallback / RPC-only for non-real-time or retired datasets), including `evmLog` → `log`, `Block` ↔ `BlockData`, flipped `DataHandlerContext` generics, `block.header.number`, and continuing on the existing database without a re-sync. Temporary v2 gateway API key auth (`references/v2-auth.md`) is available only as a short-term bridge until January 10, 2027.
- **Substrate:** upgrading to `@subsquid/substrate-processor@^9` (`.setPortal()` while keeping `.setRpcEndpoint()` for runtime metadata and live blocks, unfiltered typed-request narrowing, removing v2 `specVersions` metadata URLs, no re-sync).
- **Tron:** upgrading to `@subsquid/tron-processor@^1` (`.setPortal()` while keeping `.setHttpApi()` for live blocks and internal transactions, no re-sync).
- **Solana:** upgrading to `@subsquid/solana-stream@^1.x`, removing `SolanaRpcClient`, converting block heights to slots, explicit `.setFields()` (no default fields), `block.header.number`, `supportHotBlocks: true`, and resyncing height-based databases onto slots.

**Install just this skill:**
```bash
npx skills add subsquid-labs/skills/squid-sdk/migrate-to-portal
```

[**See skill details →**](./migrate-to-portal/SKILL.md)

### squid-perf

Compare sync-time performance across one or more Squid SDK deployments. Fetches logs via the `sqd` CLI, parses per-service progress, and generates a self-contained HTML report plus a Markdown summary with wall-clock / active-time / downtime breakdowns at percentage-based block breakpoints. Also supports single-indexer mode (metrics only, no comparison).

**Invoke:** `/squid-perf`

**What it reports:**
- **Wall-clock elapsed** (headline), **active processing time** (excludes gaps > 120s), and **downtime** (wall − active) at 10 evenly-spaced breakpoints across each service's sync range.
- Tier 1 metrics from `sqd:processor` / `sqd:batch-processor` progress lines (current block, target, rate, items/sec, ETA).
- Tier 2 signals: `sqd:multicall` latency, restart detection, ERROR/WARN lines.
- Tier 3: auto-discovered logger namespaces rendered as count/mean/median/p95 tables.
- Per-service comparison tables for services present in every deployment; "solo metrics" section (with warning) for services present in only some.

**Install just this skill:**
```bash
npx skills add subsquid-labs/skills/squid-sdk/squid-perf
```

[**See skill details →**](./squid-perf/SKILL.md)

**Maintaining it:**
- `scripts/fetch-logs.sh` matches the `sqd logs` pagination prompt (`type "it" to fetch more logs`) as a literal string. Update it when the `sqd` CLI changes the prompt.
- `templates/report.html` is a bundled file that already contains the chart code. `scripts/report.mjs` fills its `<script id="__REPORT_DATA__">` slot and builds no markup of its own, so layout and styling changes mean re-bundling the template.
- The `ReportData` schema is the `TEMPLATE CONTRACT` comment inside the template. Change it together with `buildReportData` in `report.mjs`.
- `CATCHUP_GAP_BLOCKS` (10) is defined in both `parse.mjs` and `report.mjs`; keep the two equal.
- `tests/run-tests.sh` covers the cache key, the parser and the report. Run it after any script change.

## Resources

- **Squid SDK Documentation**: [docs.sqd.dev](https://docs.sqd.dev)
- **SQD**: [sqd.dev](https://sqd.dev)

## License

[Apache-2.0](../LICENSE), matching the rest of this repository.
