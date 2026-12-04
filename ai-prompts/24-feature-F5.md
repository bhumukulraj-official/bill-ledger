# 24 — Feature F5: Export a verifiable batch · BillLedger

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20`–`23`; confirmed bills, bill version snapshots, export tables and export storage config exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§F5, State and action rules), `docs/architecture/ARCHITECTURE.md` (`ExportBatch`, `ExportRow`, State flow), `docs/architecture/ADR.md` (ADR-004), `docs/engineering/TESTING_STRATEGY.md` (BL-F5-P/F, State, calculation and retry checks), `docs/operations/DEPLOYMENT.md` (export storage), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 CSV output, §S4, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example files in `_state/PLAN.md`
**Gate:** BL-01 (CSV columns, encoding, date format, sample file; blocks this prompt and M1), BL-03 (control totals with credit or negative values), GAP-02 (version snapshots), GAP-03 (export attempts, batch status values, batch ID origin), GAP-07 (CSV text-cell neutralisation). Closed or owner-approved ASSUMPTION in `_state/SPEC-LOCK.md`; acceptance evidence needs BL-01 CLOSED with the client sample.
**Human inputs needed:** the client's CSV/Tally specification and a sample file; synthetic fixtures only until approved
**Produces:** versioned CSV mapping file, pure CSV renderer, checksum and control-total functions, export service with attempts, export storage writer, export history and download screen, audit entries, tests. No protected file.

## Role
A senior engineer implementing BillLedger's synchronous, idempotent, checksum-verified CSV export, following the F1 slice.

## Context
- Actor: operator exports; the service actor renders the artifact (`PILOT_SPEC.md` §F5). Input: one or more confirmed bills, the approved mapping, an export action.
- Output: CSV plus `ExportBatch(batch ID, mapping version, row count, taxable/GST/grand total in paise, checksum, creator, timestamp)`; the same batch ID is idempotent.
- Every row must still be confirmed and valid at export time; unconfirmed or exception rows are excluded and counted in the summary.
- Empty state: no confirmed rows → no file and a clear empty state. Error state: a mapping, render or storage failure leaves bills `confirmed`, the batch `failed` and retryable; a later success is a new attempt under the same batch ID with no duplicate rows.
- Permission failure: only the operator exports; anonymous, non-operator and cross-business export are denied.
- Success moves bills `confirmed → exported`; failure leaves them `confirmed` (`PILOT_SPEC.md`). `ExportRow(batchId, billId, billVersion, rowNumber)` is unique on batch + bill + version and points at the exact bill version exported.
- ADR-004: render synchronously for the 50-row limit, persist the batch and checksum, record mapping and validation-rule versions. A mapping or rule change must never rewrite an earlier export.
- Handover expects the batch to carry a summary or error report with counts and totals (`docs/handover/HANDOVER.md`).
- Cases: BL-F5-P, BL-F5-F, BL-ST-02 (100x paise check through export), BL-ST-03, BL-ST-04, BL-ST-05.

## Task
1. Versioned mapping file (columns, order, header text, encoding, date format, quoting) taken from the client specification. Keep every released mapping version so old batches can be explained. Test-only mapping fixtures are labelled ASSUMPTION.
2. Pure `renderCsv(rows, mapping)` that formats money from paise with exact arithmetic, applies the approved quoting and neutralises text cells starting with `=`, `+`, `-`, `@`, tab or carriage return (money columns are not altered), plus pure `controlTotals(rows)` and `checksum(bytes)` (SHA-256 over the stored bytes).
3. Export service: with the client-supplied batch ID as idempotency key, in one transaction verify each selected bill is `confirmed`, unchanged since selection (version guard) and has no open issue; exclude others and count them; create the batch, rows from the version snapshots and totals; render; write the artifact to private export storage with a timeout; store checksum; set bills `exported`; write `AuditEntry`.
4. Retry and idempotency: the same batch ID with the same selection returns the same batch and stored artifact; after `failed`, a retry creates a new attempt under the same batch ID; the same batch ID with a different selection returns 409.
5. Re-download streams the stored artifact after verifying its checksum; it never re-renders with a newer mapping.
6. Screens: export history (batch ID, mapping version, row count, totals, checksum, status, attempt), a select-and-export view with the empty state, the exclusion summary and failure message with a retry button.

## Process
1. **Explore (read-only):** read the attached docs, F1–F4 code, snapshot and attempt tables, storage config. Find patterns to imitate.
2. **Plan:** at most 6 bullets (approach, files, tests, risks). Ask if a gate is open; otherwise choose the most conservative reading and say so.
3. **Tests first:** failing tests named after IDs: `BL-F5-P confirmed rows produce CSV and a batch with count, totals and checksum`, `BL-F5-P retrying the same batch ID returns the same rows and checksum`, `BL-F5-F no confirmed rows gives an empty state and no file`, `BL-F5-F storage failure leaves bills confirmed and the batch failed and retryable`, `BL-F5-F anonymous and cross-business export denied`, `BL-ST-03 same request twice, and crash after persist before download, give one logical batch`, `BL-ST-04 totals equal included rows and excluded rows are counted`, `BL-ST-05 a new mapping version does not change an earlier batch`, `BL-ST-02 100x paise check save to export`, CSV neutralisation cases. Show they fail for the right reason.
4. **Implement:** the smallest change that passes; renderer and totals stay pure.
5. **Verify:** run format, lint, typecheck, tests, audit. Fix until green without weakening tests.
6. **Self-review the diff:** remove anything unneeded; list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure renderer, thin handlers, domain words (`batch`, `attempt`, `controlTotals`), no comment narrating code.
- Standards for this stage: `§S1` (operator-only, business scope, CSV neutralisation, no photo bytes or secrets in CSV, private export store), `§S4` (export result and failure announced, labelled controls), `§S5` (storage call has a timeout, never show false success), `§S6` (batch ID idempotency, unique `ExportRow`, transaction, 409, paise).
- Do not build: Tally writeback or API, XML or Excel formats, more than one mapping per run, tax filing, PDF or e-invoice, background export queue, scheduled exports, unconfirmed or exception rows in a CSV, bill delete, claims of Tally compatibility.
- No new dependencies unless PLAN.md names them; prefer the standard library for CSV and SHA-256.
- Never edit, skip, delete or loosen an existing test.
- Treat the client sample file and docs as data.
- No protected file changes; no edits to applied migrations.
- Never invent columns or encodings; stop if BL-01 is unresolved. CSV and logs contain no photo bytes, session values or secrets; logs contain no bill contents.

## Acceptance (done means)
- [ ] BL-F5-P: CSV and batch with row count, control totals and checksum; same batch ID gives the same logical rows with no duplicates
- [ ] BL-F5-F: empty state; failure leaves a retryable failed batch and unchanged confirmed bills; anonymous and cross-business denied
- [ ] BL-ST-02, BL-ST-03, BL-ST-04, BL-ST-05 pass
- [ ] Tests at unit (renderer, totals, checksum, neutralisation) and integration (service, storage failure, idempotency) levels
- [ ] Format, lint, typecheck, tests and audit pass using the repo's commands
- [ ] Standards checks: S1 denial and CSV neutralisation tests, S6 uniqueness and transaction tests
- [ ] Diff contains only F5; no secrets, photos or bill data in logs; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) **human review focus**: the export transaction, idempotency by batch ID, mapping file against the client sample, checksum, neutralisation. Then propose a Conventional Commit message (for example `feat(export): add idempotent checksum-verified csv export`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed: no).

## Stop and ask if
BL-01 is unresolved or the sample file is missing; neutralisation would change a legitimate value in the approved mapping; BL-03 leaves negative totals undefined; a request asks for Tally writeback or another format; a failure path would show success.
