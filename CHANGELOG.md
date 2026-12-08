# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Removed a supply-chain payload that entered the repository through PR #669
  (merged 2026-10-29): a VS Code task that ran on folder open, two files named
  as web fonts whose contents were obfuscated JavaScript, a `.gitignore`
  rewritten with NUL bytes so its diff rendered as binary, and roughly 149 MB
  of committed build output. The published crate `0.1.0` and the `v0.1.0` tag
  predate the change, and no source, build input, or workflow file was
  modified by it. Details and indicators of compromise are in
  [docs/INCIDENT-REPORT.md](docs/INCIDENT-REPORT.md).
- Removed the same material from history, so it is unreachable from every ref:
  `.vscode/`, `public/` (unrelated Font Awesome assets and a README for an
  application that does not exist in this repository), `test_comfy/` (a nested
  crate with committed `target/` output, ~149 MB), and nine unreferenced scratch
  files that rewrote source with ad-hoc regexes or probed a dependency in
  isolation (`test_comfy.rs`, `patch_*.rs`, `patch_*.py`, `fix_tests.py`,
  `update_fee_calc.py`, `fix_cost_report.sh`). The code they demonstrated is
  already in `src/`, or was never adopted.
- Added `scripts/security-scan.sh`, a structural scanner that fails on text
  hidden behind a binary extension, NUL bytes in text or config files,
  committed ELF/PE binaries, editor auto-run hooks, and download-and-execute
  patterns. It scans a commit range (`--diff <base>..<head>`) or every ref and
  blob (`--history`).
- Added `.github/workflows/security.yml`: a pull-request gate that runs the
  scanner **from the base branch** against the PR range, with `contents: read`
  permissions, no `pull_request_target`, actions pinned to commit SHAs, and
  `cargo deny` plus `cargo audit`.
- Added `.github/CODEOWNERS`, `.gitattributes`, `.github/dependabot.yml`, and a
  pull-request template with a supply-chain checklist.
- Added `scripts/assert-no-known-bad.sh` and a `known-bad guard` CI job: the
  build fails if either incident blob (the obfuscated fonts, the NUL-poisoned
  `.gitignore`) or any removed path (`.vscode/`, `public/`, `test_comfy/`,
  `target2/`) is reachable from **any** ref. The banned IDs are embedded in the
  script and CI runs it from the base branch, so a pull request cannot widen the
  allowlist.
- Hardened all five workflows, not only the security gate: every action is
  pinned to a commit SHA, every job defaults to `contents: read`, and every
  checkout sets `persist-credentials: false`. `ci.yml` and `coverage.yml`
  previously ran unpinned actions with the default token while `SECURITY.md`
  claimed otherwise.
- `security.yml` now also runs `scripts/security-scan.sh --history` weekly and on
  demand, so the full-history mode is enforced rather than merely available.
- `release.yml` and `cargo-release.yml` run the known-bad guard and the
  full-history scan before creating a tag, uploading assets, or publishing to
  crates.io. Previously a tag pushed directly could reach crates.io unchecked.
- The scanner now blocks committed credential shapes (PEM private keys and
  GitHub, AWS, Slack, and Sentry token prefixes) in added lines and in
  binary-extension blobs, and the guard rejects the nine scratch files left over
  from the incident window (`test_comfy.rs`, `test_xdr.rs`, `patch_cli.rs`,
  `patch_parser.rs`, `patch_comfy.py`, `patch_diff.py`, `update_fee_calc.py`,
  `fix_tests.py`, `fix_cost_report.sh`) from the tip.
- Sensitive RPC headers supplied with `--header` / `-H` (`Authorization`,
  `X-API-Key`, `Cookie`, and similar names) are redacted from verbose logs and
  tracing output, so bearer tokens never leak into terminal or CI logs.

### Added

- `config snapshot --skip-unchanged` — compare the fetched configuration with
  the latest stored snapshot and skip the write when nothing changed.
  Timestamps, ledgers and schema versions are ignored for the comparison, the
  command exits `0` either way, and `--json` reports
  `"status": "unchanged"` when it skipped (#509).
- Config snapshots now carry an explicit `schema_version` (the initial schema
  is version `1`). Unversioned files from older releases are read as that
  version and are never rewritten by a read; files written by a newer release
  are rejected with the file name and an upgrade hint (#508).
- `wasm info --json` now includes a `function_signatures` block with each exported
  function's spec presence, raw WASM param/result counts, and parameter and
  return types; names and types are explicit `null`s when the contract spec is
  absent (#495).
- `estimate --history` — compare the current run against up to 5 previous
  cached runs of the same contract function, rendered as a trend table
  (regressions in red, improvements in green) with a `history` array in
  `--json` output (#321).
- `estimate --history` also reports per-resource ledger I/O deltas — read and
  write entries and bytes — whenever both the historical and the current run
  recorded a footprint, in a second table and as a `footprint_delta` object in
  `--json` output. Runs without a recorded footprint are reported as
  `unavailable`, never as zero usage (#530).
- `--format summary` — exactly one tab-delimited result line per successful
  `estimate` (`function`, `network`, `ledger`, `total_stroops`, `total_xlm`,
  `cpu_instructions`, `read_entries`, `write_entries`, `read_bytes`,
  `write_bytes`, `tx_size`), with documented escaping and no ANSI codes, for
  shell pipelines and batch logs (#533).
- Simulation failures now retain the RPC's machine-readable error code and a
  bounded copy of its structured details: `AppError::SimulationFailed` wraps
  `rpc::simulate::SimulationError`, whose `Display` stays a concise human
  message and whose serialized form is a stable, size-limited JSON document
  (#532).
- `docs/concepts/fee-calculation.md` — the complete fee methodology: every
  formula and unit scale, the `ConfigSetting*` XDR fields behind each rate,
  the refundable rent deposit, and the integer-arithmetic rules that keep the
  estimate in step with Stellar Core (#375).
- Resource-limit warnings — `estimate` and `estimate-all` now warn when CPU
  instructions, ledger read/write entries or bytes, or transaction size reach
  80% of the network's protocol limits, with a `warnings` array in JSON output
  (#322).
- `estimate-all --format csv` — RFC 4180-compliant CSV export with one row per
  function (`Function,Status,CPU_Instructions,...`, #324).
- `estimate-all --format markdown` — GitHub-flavored Markdown summary table,
  fee statistics, and collapsible per-function detail sections for CI PR
  comments (#325).
- `config diff --against-previous` — diff the two most recent on-disk
  snapshots against each other without contacting the live network. Works
  offline, honors `--summary` and `--json`, and errors with the snapshot count
  when fewer than two exist for the network.
- `config snapshot --retain <N>` — keep only the N most recent snapshots for a
  network, pruning older ones after the new snapshot is safely on disk.
- `config snapshot prune --older-than <DAYS>` — delete snapshots recorded more
  than D days ago. Pure file I/O, so it is safe offline and in a cron job.
- `cache list` — the read-only cache listing now accepts the same filters as
  `cache query` (`--network`, `--fn`, `--wasm-hash`, `--since`, `--to`, plus a
  new `--older-than` age filter) and is paginated with `--limit` (default 50,
  capped at 1000) and `--offset`. Without `--network` it lists entries from
  every network.
- `cache delete` — remove cached estimates by network, function, WASM hash,
  time range or age instead of clearing a whole network. Supports `--dry-run`
  (report the count, change nothing), an interactive confirmation prompt
  (skippable with `--yes`) and `--all` for an explicit whole-cache removal. A
  filter is required otherwise. Selection and deletion run in one transaction.
- Config diffs now model setting **presence** explicitly: added, removed and
  unrecognized settings are reported distinctly from numeric value changes,
  and a missing setting is never treated as a zero value.
- Unrecognized top-level fields in a stored snapshot are captured and
  surfaced in `config diff` instead of being ignored silently.
- Snapshot listings and "latest snapshot" selection are ordered by the
  timestamp embedded in the file name, so snapshots taken with different UTC
  offsets are ordered chronologically.

- `--timeout` global flag — configurable HTTP request timeout for RPC calls
  in seconds (default 30).
- `--max-retries` global flag — configurable maximum number of retry attempts
  for transient RPC failures (default 3). 0 disables retries, so CI runs can
  opt into aggressive retries while interactive use can fail fast.
- `config diff --summary` — print a single-line summary
  (`X pricing changes, Y non-pricing changes`) instead of the full diff, for CI
  status lines. Exit code and auto-save side effects are unchanged.
- `CHANGELOG.md` following the Keep a Changelog format.
- `docs/migration.md` — migration guide for users coming from
  `stellar contract invoke --cost`.
- End-to-end integration tests in `tests/cli_tests.rs` covering every CLI
  command, its flags, and its offline error paths.
- CI build matrix running fmt, clippy, build, and tests on Linux, macOS, and
  Windows for cross-platform compatibility.
- `estimate-all` prints a fee/CPU **distribution box** (min/max/mean/median/
  standard deviation of fees and min/max/mean CPU instructions) and exposes the
  same statistics as a `fee_distribution` object in `--json` output.
- Report headers show `Simulated at ledger sequence: <n>` and JSON reports
  serialize the ledger as `ledger_sequence`.

### Changed

- `cache list` now lists entries from **every** network unless `--network` is
  given (it used to default to `testnet` only), matching `cache query`. The
  `--json` output is unchanged: a JSON array of cached-estimate records.
- `estimate-all --json` now emits an object (`{ "functions": [...],
  "fee_distribution": { ... } }`) instead of a bare array; the per-function
  records moved under the `functions` key.
- Renamed the report field `rpc_latency_ms` to `simulation_duration_ms`
  (JSON key, CSV column, and Markdown/table labels) to match the simulation
  round-trip semantics it measures.

### Deprecated

- No public APIs were deprecated in this release cycle.

### Removed

- No public APIs were removed in this release cycle.

### Fixed

- `config snapshot` no longer prints its four summary lines twice in table
  mode, and `--quiet` is now honoured for them. CSV and Markdown output no
  longer has the human-readable summary mixed into it, so each format stays
  parseable.
- The CLI no longer overflows the stack on Windows. `clap`'s derive macros
  build the whole command tree on the stack, which needs close to a megabyte
  in an unoptimized build, while the main thread of a Windows process is
  capped at 1 MiB by the linker. Every invocation — even `--help` — aborted
  with a stack overflow. The CLI now runs on a dedicated thread with an 8 MiB
  stack; output and exit codes are unchanged.
- `cache delete --all` can no longer be combined with a filter. `--all` means
  "every cached estimate on every network", and a stray `--network` used to
  silently narrow it; the combination is now rejected and nothing is deleted.
- Snapshot retention never deletes the newest snapshot for a network, however
  old it is or however small `--retain` is, so a `config diff` always has a
  pair left to compare.
- `webpki-roots`, `webpki-root-certs` and `rustls-webpki` bumped to their
  patched releases, which drop the distrusted `emSign ECC Root CA - G3`
  certificate (RUSTSEC-2026-0381/0382/0383) and clear the `cargo deny`
  advisory check.
- Restore the `cache stats` subcommand wiring that a CLI refactor merge
  dropped, leaving `cmd_cache_stats` unreachable dead code.
- WASM function signatures are now resolved against the *defined* function
  index space, so export arities stay correct for modules that import
  functions.
- Malformed `contractspecv0` / `contractmetav0` custom sections now fail with
  the section name in the error instead of being silently discarded.
- Invalid WebAssembly input reports `not a valid WebAssembly binary` instead
  of a bare validator message.
- Restore the WebSocket RPC client (`rpc::ws`) after the merge of `main`
  dropped its `AppError` variants and `resolve_ws_endpoint`, which broke
  compilation and red-flagged every CI job.

## [0.1.0] - 2026-08-13

Initial release. Everything below landed in the run-up to `0.1.0`; the list is
grouped by area rather than by commit.

### Added

#### Commands

- `estimate` — simulate a single contract invocation (or a WASM upload when
  `--fn` is omitted) and print a cost report as a table or JSON.
  Flags: `--wasm`, `--network`, `--rpc-url`, `--fn`, `--id`, `--arg`, `--json`.
- `estimate-all` — enumerate every exported contract function and estimate each
  one, with spec-driven signatures decoded from the `contractspecv0` custom
  section. Flags: `--wasm`, `--network`, `--id`, `--json`.
- `config snapshot` — fetch all six `ConfigSetting*` ledger entries and save a
  timestamped snapshot under `~/.soroban-cost-estimator/snapshots/`.
  Flags: `--network`, `--out`, `--json`.
- `config diff` — diff the live network config against a stored snapshot,
  flagging pricing changes and cross-referencing cached estimates that the
  change may have made stale. Exits `1` when pricing changed.
  Flags: `--network`, `--against`.
- `watch` — poll the network config on an interval and print a diff whenever
  one appears. Flags: `--network`, `--interval` (accepts `s`/`m`/`h`/`d`
  suffixes, or a bare number of seconds).

#### Core

- Unified `AppError` enum and `AppResult<T>` alias covering I/O, RPC, XDR,
  WASM, snapshot, simulation, fee-calculation, and JSON failures — no
  `unwrap()`/`expect()` outside tests.
- WASM loader that validates the module and enumerates exported functions,
  with typed parameters decoded from the contract spec when present.
- Minimal JSON-RPC 2.0 client with well-known endpoint resolution for
  `testnet`, `mainnet`, and `futurenet`, overridable via `--rpc-url`.
- `simulateTransaction` wrapper that parses resources from both legacy `cost`
  responses and modern `transactionData` XDR.
- Fee calculator deriving the non-refundable and refundable components
  independently from live network config rates, with `(units * rate) / scale`
  math that preserves precision.
- Cost report rendering in both table and JSON form.
- Typed config-snapshot model for the six `ConfigSetting` types, a file-backed
  snapshot store, and a field-level diff that flags pricing-relevant changes.
- Estimate cache under `~/.soroban-cost-estimator/cache/`, keyed by WASM hash,
  function name, and argument hash, used to detect stale estimates.
- XDR decode helpers and a simulation transaction envelope builder.
- Graceful shutdown for `watch` on `SIGINT`/`SIGTERM` — the in-flight poll is
  cancelled rather than writing a partial snapshot.
- Loud failure when a simulation returns neither cost data nor a latest
  ledger, instead of silently printing an all-zero report.
- A warning naming any `ConfigSetting*` fee-rate source that could not be
  fetched, so an understated non-refundable fee is never silent.
- Real Soroban `increment` contract fixture plus a WASM generator binary
  (`gen_test_wasm`).

#### Project

- Integration tests for the CLI, cache, config diff, and WASM parser.
- CI workflow gating on `cargo fmt`, `cargo clippy -D warnings`, build, and
  `cargo test`.
- GitBook documentation site: introduction, installation, concepts (resource
  fees, config drift, caching), a command reference for all five commands,
  architecture, verification, contributing, and FAQ.
- Dual MIT / Apache-2.0 licensing.
- README with quick start, the differentiator writeup, live testnet
  verification numbers, and CI gate documentation.

### Fixed

- Fee calculation derived the refundable component by subtraction; it is now
  derived independently from config rates.
- Repository metadata pointed at the wrong org.
- Relative documentation links that did not resolve on GitBook.
- Infallible `expect()` in the `parse_arg_scval` fallback path replaced with
  a real fallible path.

[Unreleased]: https://github.com/Stellar-Cost-Labs/soroban-cost-estimator/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/Stellar-Cost-Labs/soroban-cost-estimator/releases/tag/v0.1.0
