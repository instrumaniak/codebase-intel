# Index fault-injection playbook

Companion to [`architecture.md` §7 Failure modes](../planning-artifacts/architecture.md#7-failure-modes).
Goal: prove the index stays consistent when its dependencies fail, and that
recovery is always `index --full` rather than manual surgery.

## Fault layers

| Layer | Inject | Expected behavior |
|---|---|---|
| Ollama HTTP (`wiremock`) | 500, timeout, malformed embedding, wrong dims, never-settle | Circuit breaker after 3 failures ⇒ FTS-only, `degraded: true`, auto re-probe; wrong dims refuse vector ops with reindex instruction |
| Index transaction | Fail point after delete, after chunk insert, before commit | Per-file transaction rolls back; previous file state intact; manifest unchanged |
| Process lifecycle | Kill -9 at a deterministic mid-reindex point; client disconnect during inline build | WAL snapshot shows only committed files; next run reconciles by hash; `--full` if paranoid |
| Lock | Two servers reindex concurrently | Loser gets `busy`, serves stale results with note; no corrupt merge |
| Disk | Simulated ENOSPC during commit | Transaction rollback, `ok:false` with actionable reason |
| DB file | Truncate/corrupt copy in tempdir | `index_status` reports `corrupt`; search refuses; `--full` rebuild green |
| File vanished | Delete a file between walk and read | File skipped, counted in report; run continues |

## Deterministic schedules beat probabilities

"30% of requests fail" is fine for nightly discovery, bad for CI. Use decision
tables: `["inject", "pass", "pass"]` — fail the first call, pass the retry. This
exercises the circuit breaker and recovery path every run and keeps seeds stable.

## Safety rules

- Tests use **tempdir DBs only**; the production index path is never touched
  (`testutil` enforces this). No network outside localhost Ollama, which is
  mocked in tests.
- Corruption and kill experiments run against copies of a fixture index, never
  a developer's real index.
- After every injected fault, assert via a *different* read path: `index_status`,
  a direct SQL query, and a `code_search` call must agree.
- Never use wall-clock sleeps to wait out a fault; wait on the specific state
  transition or mocked response.

## Verification contract

Each fault test must include: exact command with working directory, a named
failure signal (`isError` code, `degraded: true`, `busy`, `corrupt`), a second
read path proving consistency, and a planted-defect self-test showing the
assertion fails before the recovery logic is restored.
