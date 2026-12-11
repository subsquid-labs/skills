# Changelog

What changed in each release of the SQD agent skills, newest first. Entries
describe what changed for you as a user of the skills; the full commit-level
detail lives in the auto-generated section of each
[GitHub release](https://github.com/subsquid-labs/skills/releases).

## Unreleased

## December 11, 2026 — v1.1.2

### Improved

- `pipes-sdk` adds a working factory recipe for recent windows (history pass plus a
  batched `viem` Multicall3 emitter confirmation fallback), rewrites `PATTERNS.md`
  around runnable `1.0.x` decoder layouts, replaces `VALIDATION.md` with five checks
  covering EVM, Solana, Hyperliquid, external RPC/candle verification, and token
  decimals, adds `tsc --noEmit` to build setup, and reflects `@subsquid/pipes`
  `1.0.1` (`@subsquid/pipes/testing` loads without `viem`, exported progress types,
  and accurate progress logging).
- `portal` documents single-transaction trace lookups from a tx hash, joining
  Bitcoin outputs to parent `txid` via `transactionIndex`, checking returned block
  timestamps against the requested window, and using `curl` instead of Python's
  default `urllib` (which receives `403`).
- `migrate-to-portal` records a `tsc --noEmit` baseline before edits, ships a
  runnable Solana height-to-slot bisection script, verifies stored rows against an
  RPC before declaring done, and documents regenerating stale `@subsquid/evm-abi`
  (`fun` → `func`) ABI modules.

### Fixed

- `migrate-to-portal` removes `* 1000` from the Solana example and adds a dedicated
  millisecond-timestamp migration step because `@subsquid/solana-stream` `1.x`
  already delivers `block.header.timestamp` in milliseconds.
- `pipes-sdk` removes the non-existent `wildcardContracts` option, wrong
  `factory_contracts` SQLite table name, and contradictory `sync`-clearing advice
  from `PATTERNS.md`, aligns `SCHEMA_GUIDE.md` with the CLI's `UInt256`/`Int256`
  and `CollapsingMergeTree(sign)` tables, notes inclusive `range.to` bounds and
  Solana instruction variants, and updates `HYPERLIQUID_GUIDE.md` and `portal` to
  state ~14 blocks/sec and that fills carry no liquidation flag.
- `portal` fixes the Solana pre-build instruction volume command to count
  instructions (`jq`) instead of blocks (`wc -l`).

## December 11, 2026 — v1.1.1

### New

- `migrate-to-portal` now covers Substrate (`@subsquid/substrate-processor@^9`) and
  Tron (`@subsquid/tron-processor@^1`) Portal migrations alongside EVM and Solana,
  and surfaces the **January 10, 2027 at 12:00 UTC** v2 archive gateway hard
  shutdown across code, environment variables, backfills, and Substrate typegen
  metadata.

### Improved

- `pipes-sdk` now scaffolds and documents the stable `1.0.0` releases of Pipes SDK,
  CLI, and UI. Generated projects use `npx @subsquid/pipes-cli@1.0.0`, automatic
  proxy ABI resolution with `@subsquid/evm-typegen@^4`, ClickHouse 26.8 (`DateTime`
  seconds), Drizzle `tablesFilter`, and clean `SIGTERM`/`SIGINT` shutdown, and the
  references cover Portal API keys, strict EVM block schemas with built-in chain
  presets, experimental Portal + JSON-RPC fallback, factory resume checks, automatic
  Postgres snapshot evolution, Pipes UI `config.yaml` setup, and BigQuery `1.0.0`
  stream cleanup and DML retries.
- `portal` reflects Portal `v0.17.0` adaptive stream windows and byte-budget
  overload responses, links `status.sqd.dev` for live incident checks, and updates
  MCP and setup guidance for Portal MCP `v0.8.7` (direct EVM, Solana, and Bitcoin
  transaction and address lookups, Tron convenience tools, non-EVM schema resources,
  and Pipes SDK `1.0.0` API key wiring).
- `migrate-to-portal` keeps an EVM squid's database: the migrated squid continues
  from the last block it processed instead of re-syncing, and the skill lists the
  conditions for that and the two old-handler traps the switch can expose.
- `migrate-to-portal` chooses the EVM data source from the dataset's metadata: Portal
  for real-time datasets, Portal with an RPC fallback for datasets without real-time
  data (`@subsquid/squid-sdk` `0.9.x` failover), and the RPC source for networks
  without a Portal dataset.

### Fixed

- `pipes-sdk` fixes the `defineAbi` import path (`@subsquid/pipes/evm`), updates
  RPC latency watcher examples to iterate `LatencySample[]`, replaces internal
  `readAll` in testing examples with `for await`, removes stale CLI `beta.3`
  typegen-5 and `DateTime(3)` millisecond claims, and fixes a broken
  `DEPLOYMENT_OPTIONS.md` reference in `PATTERNS.md`.
- `portal` removes the stale Tron timestamp approximation caveat (fixed in Portal
  `v0.16.5`), the future-clamping caveat (no longer reproduces), and the outdated
  claim that MCP lacks Bitcoin address filtering.
- `squid-perf` fixes a broken 404 CLI docs link and a redirecting auth docs link in
  `scripts/preflight.sh`.
- `migrate-to-portal` names the first releases with the fixes the EVM migration
  needs: `@subsquid/squid-sdk` 0.8.0 (the fallback leaves a Portal dataset without
  real-time data at its head; RPC filters match case-insensitively) and
  `@subsquid/batch-processor` 1.1.1 (deep forks after the switch).
- `migrate-to-portal` upgrades `@subsquid/typeorm-store` along with the processor
  packages. Older stores failed to compile, or crashed on the first batch.
- The `RpcClient` for contract calls now gets the retry and timeout settings that
  `evm-processor` used. Before, the first rate-limit response from the RPC
  endpoint stopped the squid.
- The list of `evm-processor` default fields to carry over now includes
  `trace.error`, `stateDiff.prev` and `stateDiff.next`.
- The EVM RPC and fallback examples take separate Portal and RPC URLs and a
  `network` preset, and the skill maps `evm-processor`'s trace and state-diff
  settings to the RPC source. Before, a squid that used debug state diffs lost
  them, which fails on OP-stack nodes.
- The fallback recipe keeps the RPC endpoint's `rateLimit`, and the Portal-only
  instructions apply only to datasets with real-time data or finalized-only squids.
- The skill no longer says an RPC source without `rpc.finalityConfirmation` always
  uses the node's `finalized` block: a `network` preset can set its own value.

## November 11, 2026 — v1.1.0

### New

- `pipes-sdk` now covers BigQuery as a first-class sink: the GCP prerequisites,
  the partitioning and clustering choices that are locked in the moment a table
  is created, how forks and crashes are repaired, the target's error codes, and
  how to query the resulting tables without running up a bill.

### Improved

- `portal` handles setup requests such as the Portal app's "Onboard your agent"
  prompt: it adds the Portal MCP server for Claude Code, Codex, Cursor and VS Code,
  stores a Portal API key outside version control, sends it as
  `Authorization: Bearer` (or `x-api-key`), checks it with a one-block stream
  request, and explains each `403` code. `pipes-sdk` shows how to pass the key
  to the Portal client.
- `portal` now routes Tron questions to the `portal_tron_query_logs` and
  `portal_tron_query_transactions` MCP tools and EVM internal-call questions to
  `portal_evm_query_traces`, and points at the server's `sqd://investigations`
  workflow guide.
- `portal` checks an MCP result before stating a fact from it: whether every
  matching row is present, how current the indexed data is, and whether more
  pages remain. An answer built on a partial result says so.
- `pipes-sdk` connection examples use injected credentials or protected client files,
  and diagnostics keep secret values out of terminal output.
- `pipes-sdk` and `portal` validate fetched data before using it in tool requests;
  custom ABI generation uses reviewed local JSON inputs.
- Every skill declares its Apache-2.0 license in its frontmatter, so a skill
  installed on its own carries its license terms.
- `migrate-to-portal` and `squid-perf` describe their triggers more precisely,
  and `migrate-to-portal` links to the current documentation URLs instead of
  redirecting ones.
- `pipes-sdk` settles the database environment before scaffolding and never
  starts a Docker container without explicit confirmation, and a new pattern
  table routes an indexer request to the right decoder layout (single
  contract, fixed list, factory, topic0-only, several ABIs, one or many tables).
- All four skills are rewritten for the agent that runs them. Each is a short
  list of numbered steps that end on a condition the agent can check ("Done
  when the slug answers 200"), with chain-specific and target-specific detail
  in references that load only when needed. The skills take less context
  (`portal` 499 lines to 183, `migrate-to-portal` 481 to 84, `pipes-sdk` 294 to
  194) and an agent follows the same process on every run.
- `portal` reads the MCP tool catalog from the live server (`sqd://tools`)
  instead of a table that went stale with each server release, continues a
  Stream API response that ends before `toBlock`, and tells the user when a
  dataset is retired or has an announced end date instead of substituting a
  similar name.
- `migrate-to-portal` keeps the steps both chains share in `SKILL.md` and moves
  the EVM and Solana procedures into one reference each. It ends on three
  checks (no v2 code left, a clean type-check, a local run that processes
  blocks), and covers what changed upstream: Portal clients retry for about
  five minutes by default from `@subsquid/evm-stream` 0.1.4 and
  `@subsquid/solana-stream` 1.2.1, the `@subsquid/squid-sdk` fallback data
  source fails over between Portal and RPC, and a dedicated Portal takes its
  key in an `x-api-key` header.
- `pipes-sdk` covers Pipes SDK 1.0.0-beta.7 to beta.11 and CLI 1.0.0-beta.3:
  `store.removeRowsAfter` in ClickHouse rollbacks, `program` on the Solana
  instruction decoder, the `mockPortal` test helper, the stalled-response
  watchdog, and the coded errors the SDK now raises at startup (`E0003`,
  `E0004`, `E1006`, `E2321`, `E2411`, `E2426`).
- `squid-perf` explains how to read its report: what each of the three times
  means, where a sync is considered finished, and what each warning says about
  the numbers next to it.
- `AGENTS.md` describes how to write a skill for this repository: a
  description that lists one trigger per case, steps with completion criteria,
  one source for each fact, and instructions phrased as the behaviour wanted.

### Fixed

- `pipes-sdk` version notes match the npm registry on 2026-11-11:
  `@subsquid/pipes` 1.0.0-beta.11 and `@subsquid/pipes-cli` 1.0.0-beta.3 are
  both the `latest` tag, and a generated project pins `^1.0.0-beta.10`. The
  warning that `pipes-cli@latest` is a stale alpha is gone because it no longer
  is.
- The Portal dataset catalog matches the live catalog on 2026-11-11: 106 public
  entries, 34 of them real-time (Katana joined). Moonbeam, Moonriver, Polygon
  zkEVM, Taiko, Blast, Abstract, Gravity Alpha, Enjin and the legacy testnets
  retired since September moved to a dated retirement list, and the
  repository no longer quotes a network count that drifts.
- `pipes-sdk` handles a break in new `custom` EVM projects: CLI 1.0.0-beta.3
  generates contract types with typegen 5, which the generated project cannot
  load (`ERR_MODULE_NOT_FOUND` on the first run). The skill regenerates them
  with typegen 4.6.0 before starting the indexer. Reported upstream as
  [subsquid/pipes-sdk#220](https://github.com/subsquid/pipes-sdk/issues/220).
- `portal` Substrate examples for Frontier EVM logs use Astar; they used
  Moonbeam, whose datasets retired on 2026-09-22.
- `migrate-to-portal` no longer offers a gateway API key as a way to keep a
  Solana squid on v2. The Solana v2 gateway has held only the last 30 days of
  data since 2026-06-01, so the skill sends Solana squids to Portal.
- The `squid-sdk` README no longer claims an MIT license or a v2 API-key step
  for Solana; both now match the skills and the repository license.

## August 28, 2026 — v1.0.0

### New

- Published the initial set of four SQD agent skills: `pipes-sdk` for building
  and deploying indexers, `portal` for querying blockchain data across 140+
  networks, `migrate-to-portal` for moving a v2 Squid onto Portal, and
  `squid-perf` for comparing indexer sync times.
- Skills can now be pinned to an exact release instead of tracking whatever is
  on `main`:

  ```bash
  npx skills add subsquid-labs/skills#v1.0.0
  npx skills add subsquid-labs/skills#v1.0.0@portal
  ```

- Every release now attaches a `sqd-skills.tar.gz` bundle of all four skills,
  always reachable at
  `https://github.com/subsquid-labs/skills/releases/latest/download/sqd-skills.tar.gz`.
- Each release lists the exact skill versions it contains, so a release answers
  which version of a given skill you are installing.
