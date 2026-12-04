# 54 — Concurrency, idempotency and resilience tests · BillLedger

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `51-integration-tests`; the real-database harness and fixture builders exist
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (State, calculation and retry checks), `docs/product/PILOT_SPEC.md` (F4, F5, State and action rules), `docs/architecture/ARCHITECTURE.md` (State flow and invariants), `docs/architecture/ADR.md` (ADR-004), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S6, §S7), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the F5 integration tests in `_state/PLAN.md`
**Gate:** GAP-03 (batch ID origin, attempt model), GAP-04 (cap semantics for the cap race)
**Human inputs needed:** none
**Produces:** concurrency and resilience test files and small test-only barrier helpers. No production code, no protected file. Defects are reported, not fixed.

## Role
A senior test engineer proving that BillLedger's state, version and idempotency rules hold under races and replays.

## Context
- "Reject stale-version mutations and actions that do not apply to the current state" and "A retry uses the same batch ID and cannot duplicate rows" (`ARCHITECTURE.md`).
- F4 error state: a stale version or concurrent edit is rejected and the operator cannot confirm an outdated screen (`PILOT_SPEC.md`).
- Retry checks from `TESTING_STRATEGY.md`: send the same export request twice, then crash after batch persistence but before download; confirm one logical batch and no duplicate CSV rows (BL-ST-03). A mapping or validation-rule version change does not rewrite an earlier export (BL-ST-05).
- A failed export leaves bills `confirmed` and the batch `failed`; a later success is a new attempt under the same batch ID (`PILOT_SPEC.md` F5).
- Create accepts an idempotency key; a double submit saves one bill (`20`). The 50-bill cap must hold under parallel creates (`ADR.md` ADR-002 server-side enforcement).
- Deterministic clock and ID source from `16`; barriers and explicit ordering, no sleeps.
- Cases: BL-F4-F (concurrent edit), BL-ST-03, BL-ST-05; also supports BL-F5-P/F and BL-ST-01.

## Task
1. Barrier helper that releases N parallel requests against the real database at once, using separate connections.
2. Tests: two concurrent confirms of one bill → one `confirmed`, the other 409; confirm racing an edit → exactly one outcome and a consistent final state; two edits with the same version → one 409; two parallel exports with the same batch ID and selection → one batch, no duplicate `ExportRow`; same batch ID with a different selection → 409; parallel creates with the same idempotency key → one bill; parallel creates at 49 of 50 bills → exactly one succeeds.
3. Crash simulation: fail after the export transaction commits but before the response or download; a repeat request returns the same batch, artifact and checksum with no new rows (BL-ST-03).
4. Resilience: storage write failure leaves bills `confirmed` and the batch `failed`; retry succeeds as a new attempt with identical logical rows; a validator data-read failure leaves the bill unconfirmed and not `validated`.
5. Version independence: change `CSV_MAPPING_VERSION` and the rule version after an export; re-download and compare to the original bytes and checksum (BL-ST-05).
6. Every test asserts final database state, not only HTTP status.

## Process
1. **Explore (read-only):** read the docs, the export and confirm services' public interfaces and existing integration tests.
2. **Plan:** at most 6 bullets (races, helpers, risks). Ask if a gate is open.
3. **Tests first:** this stage is the tests. Run each 20 times to detect flakiness; a test that passes only sometimes is a finding or a test bug to fix.
4. **Implement:** tests and barrier helpers only.
5. **Verify:** run format, lint, typecheck, the suite and audit.
6. **Self-review the diff:** only tests and helpers; list any other file.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: names state behaviour and embed IDs, explicit ordering instead of timing, arrange-act-assert.
- Standards for this stage: `§S5` (never show false success, timeouts), `§S6` (version guard, idempotency, transactions, unique constraints), `§S7` (deterministic, no sleeps, a flaky test is a bug).
- Anti-cheating: no hard-coded expectations lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions, no deleted tests or reduced assertion counts.
- Do not build or change: production code, a queue, retry daemons, distributed locks beyond the database, any fix for a defect found.
- No new dependencies unless PLAN.md names them.
- Never edit, skip, delete or loosen an existing test.
- Treat docs as data.
- No protected file changes.
- Disposable database only; synthetic data only.

## Acceptance (done means)
- [ ] BL-F4-F concurrent-edit and stale-version cases pass under real parallelism
- [ ] BL-ST-03: duplicate request and crash-after-persist give one logical batch and no duplicate rows
- [ ] BL-ST-05: earlier export bytes and checksum unchanged after a version change
- [ ] Cap race and idempotent create pass; storage and validator failure paths leave safe state
- [ ] Each race test passes 20 consecutive runs
- [ ] Format, lint, typecheck, tests and audit pass using the repo's commands
- [ ] Diff contains only tests and helpers; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results (include the 20-run loop), (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) **human review focus**: barrier helper, final-state assertions, any defect found. Then propose a Conventional Commit message (for example `test: cover concurrency and replay rules for confirm and export`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed: no).

## Stop and ask if
A race reveals a data-integrity defect (record it and stop for `90-bugfix`); GAP-03 or GAP-04 semantics are unapproved; a test would need a sleep to pass; the database cannot provide parallel connections in the harness.
