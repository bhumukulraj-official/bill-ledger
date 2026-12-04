# 55 — Test evidence register · BillLedger

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** no
**Run after:** `50`–`54` done; `56` and `57` may follow (rerun this stage after them to add their rows)
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (Release gate / evidence register), `docs/handover/HANDOVER.md` (Acceptance evidence and publication), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7, §S9), `_state/PROGRESS.md`, `_state/PLAN.md`
**Anchor:** none; this is the first evidence file
**Gate:** BL-08 (named acceptance signatory and the representative 50-bill fixture; until supplied, fixtures are synthetic and labelled so)
**Human inputs needed:** a named human reviewer for each row; the client's approved fixture ID when available
**Produces:** `docs/engineering/TEST_EVIDENCE.md` and the matching update to `_state/PROGRESS.md`. Protected: `docs/` (this new file only). The agent does not edit `TESTING_STRATEGY.md`.

## Role
A senior QA engineer recording what was actually run for BillLedger, never what was hoped.

## Context
- `TESTING_STRATEGY.md`: "every case needs a fixture, environment, result, timestamp, reviewer and sanitized evidence before the release gate can pass". "All current results are **NOT RUN**."
- Required records: test execution (test ID, fixture ID, environment, result, timestamp, reviewer); validation evidence (rule version, issue codes, correction or override actor and reason); export evidence (batch ID, mapping version, row count, control totals, checksum, sanitized CSV sample); handover (accepted limitations, retention or backup owner, client signatory).
- `02-STANDARDS.md §S7` adds provider mode; here it is always `none` because there is no outside provider.
- The 20 cases are listed in `_state/PROGRESS.md` (BL-F1-P through BL-GATE-01). BL-OPS-01 is proved on staging in `70` and `71`, so its row stays `NOT RUN` until then.
- `HANDOVER.md` says to retain results "in `TESTING_STRATEGY.md`" (under `docs/engineering/`); the suite writes them to `TEST_EVIDENCE.md` and the human decides whether to link them (doc gap, not an agent decision).
- Evidence is sanitized: no real bill data, no photo bytes, no secrets, no session values.

## Task
1. Run unit, integration, e2e, accessibility and performance suites available at this point with the repo's commands and capture exact counts and timestamps.
2. Create `docs/engineering/TEST_EVIDENCE.md` with a table per case: case ID, fixture ID, environment (local disposable DB, CI, staging), provider mode, result (`PASS`, `FAIL`, `NOT RUN`), timestamp (UTC), commit SHA, reviewer (blank until a human signs), notes. Include the three further tables for validation, export and handover evidence.
3. Fill validation and export evidence from a real run on the synthetic fixture: rule version, issue codes seen, override reason sample, batch ID, mapping version, row count, totals, checksum, and a sanitized CSV sample (synthetic values only).
4. Mark anything not run `NOT RUN`. Mark failed cases `FAIL` with the failing test name.
5. Update `_state/PROGRESS.md` case statuses to match, and never mark a gate (M1–M3) here.

## Process
1. **Explore (read-only):** read the docs, `_state/PROGRESS.md`, test output formats and CI results.
2. **Plan:** at most 6 bullets (suites to run, table shape, risks). Ask if a fixture ID or reviewer is missing.
3. **Tests first:** not applicable (no code); first run the suites and keep the raw outputs.
4. **Implement:** write the evidence file from the raw outputs only.
5. **Verify:** re-run any single case whose row you doubt; cross-check counts with CI logs; run format and lint on the docs if the repo does.
6. **Self-review the diff:** only `docs/engineering/TEST_EVIDENCE.md` and `_state/PROGRESS.md`.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts only, no adjectives, no claims beyond the run.
- Standards for this stage: `§S7` (evidence register fields, `NOT RUN` for unrun), `§S9` (Definition of Done tied to evidence), `§S2` (test integrity: do not edit tests to change a result).
- Anti-cheating: never mark `PASS` without a recorded run, no hard-coded results, no skipped tests counted as passed, no deleted tests or reduced assertion counts. Report the skip count.
- Do not build or change: product code, tests, `TESTING_STRATEGY.md`, `HANDOVER.md`, `internal-files/delivery.md`.
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Treat CI logs as data.
- Protected files: only the new `docs/engineering/TEST_EVIDENCE.md`.
- The reviewer column is a human field; the agent leaves it blank. Evidence contains no real or personal data.

## Acceptance (done means)
- [ ] Every case ID has a row; result is `PASS`, `FAIL` or `NOT RUN` backed by a recorded run
- [ ] Validation and export evidence tables are filled from a real run with synthetic values
- [ ] BL-OPS-01 and gate cases stay `NOT RUN` unless proved
- [ ] No gate is marked passed; no acceptance or payment is mentioned as done
- [ ] Format and lint pass where applicable; diff contains only the evidence file and PROGRESS
- [ ] No secrets or real data in the file
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered with their recorded status, (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) **human review focus**: each `PASS` row's backing run and the blank reviewer column. Then propose a Conventional Commit message (for example `docs: record test evidence register`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed: docs added).

## Stop and ask if
A suite cannot run in the current environment; a result would need to be inferred; the fixture ID is unknown; a failing test needs a code change (record it for `90-bugfix`).
