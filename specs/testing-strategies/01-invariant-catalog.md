# Invariant catalog

Derived from the PRD, ADRs and `architecture.md`. These are the properties worth
encoding as generated tests. **This document is hand-maintained**; when an
invariant is validated or changed, update it here and in the owning spec.

## Indexer / chunker

- **Byte tiling (universal):** for every indexed file, chunks sorted by
  `start_byte` are contiguous, non-overlapping, and cover every source byte
  exactly once. Compare **source byte spans**, not concatenated text (chunk text
  carries a path/breadcrumb header). Never weaken this test to "covered" without
  "exactly once".
- **Manifest parity:** after any index or reindex run, the `files` table matches
  the walked tree (path, blake3 hash, mtime, size). Deleted files have no chunk
  rows; renamed files are delete + add.
- **FTS sync:** for every chunk row, `chunks_fts` has exactly one matching row;
  deletion removes it. Trigger-enforced only — application code never maintains
  `chunks_fts` by hand. Check with `PRAGMA integrity_check` and explicit counts.
- **No secret indexed:** no path matching the canonical exclusion list
  (`architecture.md` §8) appears in `files`, `chunks` or FTS results, whether
  tracked or untracked.
- **File classification:** every indexed file has a valid `file_class`
  (`source|test|spec|config|doc|fixture|asset`); filters over it are monotone
  subsets of the unfiltered result set.

## Store / SQLite

- **WAL + pragmas per connection:** every `Store::open` applies journal mode,
  synchronous, mmap, busy timeout and `foreign_keys = ON`; CASCADE and trigger
  behavior are inert otherwise.
- **Per-file atomicity:** a delete+insert of a file's chunks and vectors commits
  as one transaction; readers on a WAL snapshot never see a half-updated file.
- **Idempotent reindex:** a no-change run writes nothing and reports zero changed
  files; reindex twice == reindex once.
- **Disposable recovery:** a corrupt DB is detected by `index_status` and fixed
  by `index --full`; no manual surgery, no writes outside the index path.
- **Schema version:** `meta.schema_version` matches the embedded DDL; a bump
  means drop-and-rebuild until post-1.0 (no hand-edited migrations).

## Retrieval / ranking

- **Determinism:** identical query + index state ⇒ identical ranked results;
  tie-break by `(score, chunk_id)`; no clocks or unseeded randomness.
- **Pre-fusion filters:** `path_prefix`, `kind`, `lang`, `file_class` are applied
  inside both candidate queries so a filtered search returns real top-N within
  the filter, not post-filtered scraps.
- **Bounded boosts:** multiplicative boosts (×1.5 / ×1.25 / ×1.1) never dominate
  fusion; non-matching candidates remain ×1.0.
- **Exact-cosine parity:** sqlite-vec scalar `vec_distance_cosine` and the
  in-Rust fallback return the same filtered row set and ranking for generated
  vectors (ADR 002).
- **Degraded mode:** Ollama failure ⇒ FTS-only results tagged `degraded: true`,
  no panic, automatic re-probe, no mixed embedding dimensions.
- **Compact output:** every result has repo-relative path + line span; total
  output stays within the token budget (~2,000 tokens default).

## MCP surface

- **stdout purity:** in `serve` mode every stdout line parses as one JSON-RPC
  frame; logs go to stderr / `CODEBASE_INTEL_LOG`.
- **Tool-path confinement:** normalized repo-relative paths only; `..`, absolute
  paths and symlink escapes are rejected before any filesystem/DB access.
- **Staleness honesty:** results include a one-line note when `stale: true`;
  agents are instructed to `reindex` before trusting them.
- **Lock discipline:** concurrent reindex loses gracefully (`busy`) and serves
  stale results with a note; no corrupt merge.

## Network / privacy

- **No network except localhost Ollama** (`reqwest`/`hyper` imports confined to
  `embedder.rs`); no telemetry, keys or update checks.
- **Session snapshots:** SQLite `.backup` into a temp dir, `query_only = ON`,
  deleted by default; never mine the live `opencode.db`; nothing private is
  committed.
- **Fixture hygiene:** public-repo derived fixtures only; CI secret-pattern scan
  over `tests/fixtures/**` and committed `docs/eval/*.md`.
