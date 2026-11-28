# Testing strategies — codebase-intel

This section catalogues the **generated-input / invariant-driven testing**
strategies that complement the example-based tests in
[`architecture.md` §9](../planning-artifacts/architecture.md#9-testing-strategy).
It is a **spec**: it says what we intend to test and why, not what is implemented.
Per `AGENTS.md`, task files are created via `taskpad` only after the owner has
reviewed the specs.

## Documents

| Document | Purpose |
|---|---|
| [`00-strategy-catalog.md`](./00-strategy-catalog.md) | Strategy taxonomy, when to use which, tools, CI cadence, pitfalls. |
| [`01-invariant-catalog.md`](./01-invariant-catalog.md) | Concrete invariants for the indexer, store, retrieval and MCP surface. |
| [`02-retrieval-eval-playbook.md`](./02-retrieval-eval-playbook.md) | Seeded queries, replay, coverage gates, metamorphic relations, generated reports. |
| [`03-index-fault-injection-playbook.md`](./03-index-fault-injection-playbook.md) | Ollama faults, crash points, corrupt DB, WAL/lock behavior and recovery. |

## Principles

1. **The index is a derived, disposable artifact.** Its correctness is a set of
   invariants (byte coverage, manifest parity, FTS sync), not a collection of
   golden fixtures. Rebuild with `index --full`; never hand-edit the DB.
2. **Durable inputs are committed; generated outputs are reproducible.** Seeds,
   fixture HEADs, index hashes and eval-set hashes belong in report headers. CI
   fails on stale or hand-edited generated Markdown.
3. **No vacuous passes.** Every generated test logs its seed, counts how often
   each interesting state was reached, and fails when a required state never
   occurs. A planted-defect self-test proves each gate can fail.
4. **No network outside localhost Ollama**; tests mock Ollama (`wiremock`) and
   never touch the production index path (tempdir DBs only).
5. **Determinism is a product requirement** (NFR-11): tie-break by `(score,
   chunk_id)`, no clocks or unseeded randomness in retrieval or eval paths.

## Vocabulary

| Term | Meaning here |
|---|---|
| `property-based` | Generated inputs checked against a universal law, with shrinking. |
| `stateful model` | Generated operation sequences compared to a reference model after each step. |
| `metamorphic` | A relation between outputs of related inputs (idempotence, monotonicity, reversibility). |
| `differential` | Two implementations (sqlite-vec scalar vs Rust fallback) must agree on generated inputs. |
| `fault injection` | Deterministic failure schedules (Ollama, crash points, disk, lock contention). |
| `harness self-test` | A deliberately planted defect that must make the gate fail before the fix is restored. |
| `coverage gate` | A count proving a generated run actually reached the state whose invariant it asserts. |
