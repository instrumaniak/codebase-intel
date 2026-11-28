# Strategy catalog

All strategies below share one idea: **generate scenarios, assert invariants**
instead of enumerating expected outputs. The difference is what is generated and
what counts as a failure. See the [README vocabulary](./README.md#vocabulary).

## The catalog

| Strategy | Generated | Oracle | Tooling | Cost | codebase-intel example |
|---|---|---|---|---|---|
| **Property-based** | Inputs, trees, vectors, paths | Universal laws; shrinking | `proptest` (dev-dep) | low | Random trees → chunks tile each file byte-for-byte (10k cases CI) |
| **Stateful model** | Operation sequences | DB == reference model after each step | `proptest` + tempdir index | medium | create/modify/delete/rename + reindex vs `HashMap<path, chunks>` |
| **Metamorphic** | Related inputs | Relation between outputs | `retrieval_quality.rs` | low | Reindex twice == once; unrelated file doesn't demote existing hits |
| **Monte Carlo retrieval** | Seeded natural-language queries + actions | Retrieval invariants, no crashes | Playwright-style harness in Rust | medium | Random queries over fixture repo; verify coverage, no secrets, MCP/DB agreement |
| **Differential** | Generated vectors | Two implementations agree | sqlite-vec scalar vs in-Rust cosine | medium | Same filtered row set and ranking from both paths (ADR 002) |
| **Fault injection** | Deterministic failure schedules | Consistent state and recovery | `wiremock`, fail points | medium | Fail-first Ollama 500; crash mid-reindex; corrupt DB → full rebuild |
| **Mutation testing** | Small faults in production code | Tests must fail for each mutant | `cargo-mutants --in-diff` | medium | Mutants in `rrf.rs`, `boost.rs`, `gaps.rs` on changed lines |
| **Integration / recovery** | Real fixture repo, mocked embedder | End-to-end behavior | tempdir + wiremock | medium | Index → search → top-5; kill mid-index → status → full rebuild |
| **Retrieval quality** | Golden queries (public fixtures) | Recall@10 / MRR / nDCG vs baseline | `eval`, committed baseline | high | >2% Recall@10 regression fails CI |
| **CLI / MCP contract** | Commands and JSON-RPC frames | Stable shapes, exit codes, stdout purity | `assert_cmd`, stdio test | low | `serve` emits only JSON-RPC frames on stdout |

## Choosing a strategy

```
Is the target a pure function with algebraic laws?  -> property-based
Does a bug need a sequence of file/index operations? -> stateful model
Do you know a relation but not the expected output?  -> metamorphic
Do two code paths promise identical results?         -> differential
Does the bug appear when Ollama/disk/lock fails?     -> fault injection
Is the behavior user-visible only through MCP?       -> integration / contract
Do you need to prove "search works"?                 -> retrieval quality
Are you unsure whether tests assert anything?        -> mutation testing
```

## CI cadence

1. **Every PR:** unit, property (bounded cases), stateful model (bounded commands),
   metamorphic, differential, CLI/MCP contract, retrieval-quality gate.
2. **Nightly:** larger property case counts (e.g. 100k trees), soak/Monte Carlo
   queries, full mutation sweep.
3. **Before release:** 80% line coverage floor, perf smoke, all three OS targets.

## Tooling prerequisites

None of `proptest` or `cargo-mutants` are dependency decisions yet; each task that
uses one must add and pin it deliberately. `cargo-fuzz` is **not** planned for v1 —
validation boundaries are limited and `proptest` is sufficient.

## Pitfalls

- **Oracle problem:** prefer cheap invariants (counts, uniqueness, exact tiling,
  schema parity) over full expected outputs.
- **Shrinking & replay:** log the seed; commit any shrinking regression file.
- **Vacuous passes:** a generated run that never reaches the interesting state
  proves nothing — use coverage gates and planted-defect self-tests.
- **Nondeterminism in models:** model timeouts/errors explicitly. For Ollama,
  use a scheduled failure variable in the model rather than allowing a random
  timeout that silently becomes a no-op.
- **Equivalent mutants:** document exemptions; gate on unexplained survivors on
  changed lines, not on a 100% score.

## References

- [Proptest state machine testing](https://proptest-rs.github.io/proptest/proptest/state-machine.html)
- [Property testing / stateful properties](https://propertesting.com/book_stateful_properties.html)
- [Mutation testing vs fuzzing (cargo-mutants)](https://mutants.rs/vs-fuzzing.html)
- [Advanced testing strategies](https://andrewaltimit.github.io/Documentation/docs/testing/advanced-testing.html)
