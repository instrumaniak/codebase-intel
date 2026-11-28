# Retrieval eval playbook

Companion to [`eval-spec.md`](../planning-artifacts/eval-spec.md). This document
says *how* to write the generated tests that support the eval claims.

## Recipe

1. **TDD / harness self-test first.** Plant a defect — break the RRF tie-break,
   mislabel a positive, or swap two chunk ids — show the metric or gate fails,
   restore, and record green. A "Recall@10 passes" run on already-good code
   proves nothing about the gate.
2. **Seed everything.** Query generation, dedup sampling and holdout split use a
   fixed seed. Log: seed, fixture git HEAD, index content hash, eval-set hash,
   embedder model and mocked-Ollama response trace.
3. **Generate queries from the taxonomy, not from a hand list.** For each of
   `identifier`, `error_message`, `config_ops`, `refactor`, `conceptual`, generate
   valid task-like strings; keep a committed seed list of ≥5 seeds for CI.
4. **Coverage gates.** Every bucket must produce ≥1 query; record skip counts
   for buckets a fixture cannot represent. A run with an unreachable bucket must
   report it rather than silently aggregating an overall number.
5. **Assert invariants after each query:** ranked results contain valid
   repo-relative paths and line spans; no secret-classified file; result order is
   deterministic for repeated identical queries; `degraded` flag matches the
   mocked embedder state.
6. **Compare to baseline** (baseline-relative gate, >2% Recall@10 regression
   fails). Regenerate the report and require byte-identical output on a clean
   tree; stale or hand-edited reports fail CI.

## Metamorphic relations

| Relation | Check |
|---|---|
| Reindex idempotence | Two consecutive no-change reindexes produce identical index hash and results |
| Delete + re-add | Restoring a file yields results equivalent modulo ids/timestamps |
| Irrelevant addition | Adding an unrelated file does not demote any existing top-10 hit |
| Exact identifier | An exact symbol-name query never lowers an exact match below a prefix match |
| Filter monotonicity | `path_prefix`/`kind`/`lang`/`file_class` results are subsets of unfiltered results |
| Degraded parity | With FTS-only fallback, identifier queries stay within 20% of hybrid (US-202 AC3) |

## Replay

A failing eval run must be replayable from the logged seed, fixture HEAD, index
hash and mock trace. Minimize by replaying shorter prefixes of the query list
until the failure disappears; commit the minimized seed/query as a regression
case. Never attribute a failure to "flaky retrieval" until replay is exhausted.

## Privacy

- Mine only from a `.backup` snapshot with `query_only = ON`; delete it by default.
- Public fixtures only; private `eval.jsonl` stays in the platform data dir,
  never in git. CI secret-scan over fixtures and committed reports.
- No prompt text, file content or session metadata from private repos is committed.
