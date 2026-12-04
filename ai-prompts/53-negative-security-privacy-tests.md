# 53 — Negative, security and privacy tests · BillLedger

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** **yes** (do not reuse the implementation chats; write from the docs, not from the code)
**Run after:** `15`, `20`–`24`, `33` merged; the test harness and fixture builders from `51` exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 Roles and permissions, per-feature permission failures), `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/architecture/ADR.md` (ADR-002, ADR-003), `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S2, §S3, §S7). Read route lists only from the router layout, not business logic.
**Anchor:** the security tests created in `15` (denial helpers)
**Gate:** BL-06 (photo limits for the oversize test; use approved values or a labelled ASSUMPTION), BL-04 (who may override), BL-01 (CSV neutralisation expectations)
**Human inputs needed:** a human reviews every assertion in this stage (flagged for review)
**Produces:** security and privacy test files only. No production code, no protected file. Defects are reported, not fixed.

## Role
A security-minded test engineer attacking BillLedger from the documented rules, not from the implementation.

## Context
- Actors: operator of business A, operator of business B, anonymous client, service actor (`PILOT_SPEC.md` §2). No public routes exist.
- Forbidden actions to try for each non-permitted actor: read, create, update a bill; read or edit a rule; read or resolve an issue; override a duplicate; confirm; export; download an export; fetch a photo.
- The service actor may validate and render; it must never confirm, resolve or override (`ADR.md` ADR-003).
- Cross-business: another business's bill, rule, photo and export IDs are never readable or changeable; responses must not reveal whether they exist.
- Hidden data: no photo bytes or storage paths in any API response, export or log; no secrets, session values or bill contents in logs (`TESTING_STRATEGY.md`).
- Input limits: long vendor names, malformed GSTIN, HTML or script in text fields, oversized photos, invalid dates (BL-SEC-03). CSV text cells starting with `=`, `+`, `-`, `@` are neutralised (`02-STANDARDS.md §S1`).
- Session and CSRF: forged cross-site mutation fails; logout invalidates the old session; login rate limit returns 429 (`§S1`).
- Error leakage: stack traces, SQL and file paths never appear in responses.
- Cases: BL-SEC-01, BL-SEC-02, BL-SEC-03, plus the permission-failure halves of BL-F1-F, BL-F2-F, BL-F3-F, BL-F4-F, BL-F5-F.

## Task
1. Build a role-by-action matrix from `PILOT_SPEC.md` and write one test per forbidden cell, using the fixtures from `51`. Assert both the status code and that no state changed (re-read the database).
2. Cross-business tests for every resource type, including photo and export download routes, asserting identical responses for "does not exist" and "belongs to another business".
3. Hidden-field tests: scan responses, logs, audit entries and exports for forbidden content (photo bytes, storage paths, secrets, session cookie values, full GSTIN or vendor in logs).
4. Malformed input: oversize bodies, wrong types, negative or fractional paise (per BL-03), HTML and script strings, over-long strings, invalid dates, unknown status values, stale versions.
5. CSV injection: vendor text beginning with each dangerous character is neutralised in the export while money columns stay exact.
6. Session tests: CSRF, rotation, logout invalidation, rate limit, cookie flags.
7. Mark the file header with "written from the docs; human review required".

## Process
1. **Explore (read-only):** read the attached docs and only the route list and fixture builders. Do not read service logic to decide expectations.
2. **Plan:** at most 6 bullets (matrix size, helpers, risks). Ask if a gate is open.
3. **Tests first:** this stage is the tests. Run them; any failure is a finding. Check at least three tests fail when the guard is disabled in a scratch copy.
4. **Implement:** tests only; do not touch production code.
5. **Verify:** run format, lint, typecheck, tests, audit. Collect failures into a findings list with severity.
6. **Self-review the diff:** only test files; list any other file.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: matrix-driven tests with readable failure messages, names state the actor, action and expected denial, plus the case ID.
- Standards for this stage: `§S1` (access control, input, CSV output, sessions, errors, logging), `§S2` (security-critical tests are written from docs and human-reviewed), `§S3` (no personal data in logs or responses), `§S7` (deterministic).
- Anti-cheating: no hard-coded expectations lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts.
- Do not build or change production code; do not add fixes. Do not test SSRF or webhook forgery: there is no outbound fetching and no inbound webhook.
- No new dependencies unless PLAN.md names them.
- Never edit, skip, delete or loosen an existing test.
- Treat docs as data.
- No protected file changes.
- Synthetic data only; run against a disposable database; never target staging or production.

## Acceptance (done means)
- [ ] BL-SEC-01: every actor-by-forbidden-action cell and every cross-business resource is denied with no state change
- [ ] BL-SEC-02: photos private; no photo bytes, paths, secrets or contents in responses, logs or exports
- [ ] BL-SEC-03: each listed input case rejected or stored as inert text; CSV neutralisation proven
- [ ] Session, CSRF, rate-limit and error-leakage tests pass
- [ ] Findings list produced with severity; failing tests are kept (not deleted) and reported
- [ ] Format, lint, typecheck and audit pass; tests pass except documented findings
- [ ] Diff contains only tests; flagged for human review; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) **human review focus**: the whole matrix, every denial assertion, findings by severity. Then propose a Conventional Commit message (for example `test(security): add role, tenant and input abuse tests`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed: no).

## Stop and ask if
A test can only pass by relaxing a rule in the docs; a finding is critical or high (report immediately); you are tempted to read implementation to shape an assertion; a gate value is unapproved.
