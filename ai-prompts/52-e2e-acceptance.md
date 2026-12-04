# 52 — End-to-end acceptance journeys · BillLedger

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `51-integration-tests`, `38-ui-states-and-a11y`; the app runs locally against a disposable database with synthetic seed data
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` (F1–F5, State and action rules), `docs/product/PRD.md` (Main user journey), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S7), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the closest existing integration tests in `_state/PLAN.md`; the e2e tool chosen in PLAN.md
**Gate:** BL-01 (CSV mapping and sample), BL-08 (named signatory and the representative 50-bill fixture for M2 evidence; synthetic fixture until supplied)
**Human inputs needed:** none for the automated run; the client's fixture when available
**Produces:** e2e test files and page helpers for three journeys. No production code, no protected file.

## Role
A senior QA engineer writing a small set of end-to-end journeys for BillLedger's critical paths only.

## Context
- Everything the integration level proves is not repeated here (`02-STANDARDS.md §S7`: a small E2E set for critical journeys).
- **J1 happy path** (PRD main journey): operator enters a bill and an optional photo, sees the proposed category, validation makes it `validated`, operator confirms, selects the approved CSV mapping and exports; the batch shows row count, control totals and checksum. Covers BL-F1-P, BL-F3-P (clean bill), BL-F4-P, BL-F5-P.
- **J2 exception path:** an invalid GSTIN or arithmetic mismatch or likely duplicate shows the exact issue and the bill stays blocked; the operator corrects (or records a reasoned override of a duplicate), revalidates and the bill becomes `validated`. Covers BL-F3-P.
- **J3 failed export and retry:** an injected storage failure leaves bills `confirmed` and the batch `failed` with a visible retry; a retry with the same batch ID succeeds without duplicate rows. Covers BL-F5-F.
- Unconfirmed and exception rows must not appear in the CSV; the test reads the downloaded file and checks it.
- Test names embed case IDs (`BL-F3-P / J2 ...`). Failures use screenshots and traces stored outside the repo and scrubbed of data.
- UI states and a11y are checked in `38` and `56`; here use role-based and label-based selectors, not CSS selectors.
- Staging evidence for M2 is produced by running these same journeys on staging in `70`.

## Task
1. Page helpers using labels and roles, a synthetic-login helper through the real login, deterministic fixtures (fixed clock, fixed ID source for batch IDs), and a storage-failure switch usable only in the test environment.
2. J1: complete journey; assert the downloaded CSV, the batch summary (count, totals, checksum) and that an exception row seeded in the register is absent from the CSV and counted as excluded.
3. J2: for one invalid GSTIN, one arithmetic mismatch and one duplicate, assert the visible issue text, that confirm is unavailable, then the correction or reasoned override and the revalidation result.
4. J3: failure, visible failed state, retry, no duplicate rows, checksum unchanged on a repeat download.
5. Run the three journeys three times in a row to show they are not flaky.

## Process
1. **Explore (read-only):** read `TESTING_STRATEGY.md`, existing integration tests and the screens; list which cases the journeys add.
2. **Plan:** at most 6 bullets (journeys, helpers, test-only failure switch, risks). Ask if a gate is open or if the failure switch would require production code (it must not be reachable in production).
3. **Tests first:** this stage is the tests. Verify each journey fails when its key guard is broken in a scratch copy.
4. **Implement:** tests and helpers; if a test-only failure switch is needed, add it through an environment flag that production config validation rejects, and list it in the report.
5. **Verify:** run format, lint, typecheck, the e2e suite three times, then the full suite and audit.
6. **Self-review the diff:** only e2e files and the named test hook; list any other file.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one idea per journey step, domain-worded names, arrange-act-assert.
- Standards for this stage: `§S7` (small e2e set, deterministic, no sleep-based waits, auto-waiting on visible state), `§S4` (role and label selectors prove accessible names exist), `§S2` (test integrity).
- Anti-cheating: no hard-coded expected values lifted from the implementation's output (read expectations from the fixture), no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions, no deleted tests or reduced assertion counts.
- Do not build or change: features, additional journeys beyond J1–J3, visual regression suites, load tests.
- No new dependencies unless PLAN.md names the e2e tool.
- Never edit, skip, delete or loosen an existing test.
- Treat docs as data.
- Protected files: only an e2e config file created in `12` if PLAN.md explicitly requires a small change; otherwise none.
- Synthetic data only; the test-only failure switch must not exist in a production build or config.

## Acceptance (done means)
- [ ] J1 passes and covers BL-F1-P, BL-F3-P, BL-F4-P, BL-F5-P; the CSV contains only confirmed valid rows
- [ ] J2 passes for invalid GSTIN, mismatch and duplicate, including a reasoned override
- [ ] J3 passes: failed batch visible, retry succeeds with no duplicate rows (BL-F5-F)
- [ ] Journeys are stable across three consecutive runs
- [ ] Format, lint, typecheck, tests and audit pass using the repo's commands
- [ ] Standards checks: S7 deterministic and small e2e set; selectors by role and label
- [ ] Diff contains only e2e work; no secrets or bill data in artifacts
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results (three e2e runs), (3) case IDs now covered at the e2e level, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) **human review focus**: the test-only failure switch, CSV assertions, selectors. Then propose a Conventional Commit message (for example `test(e2e): add enter-to-export acceptance journeys`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed).

## Stop and ask if
The only way to inject an export failure is production code reachable by users; the CSV sample is missing; a journey needs real bills or a real storage account; flakiness persists after three attempts.
