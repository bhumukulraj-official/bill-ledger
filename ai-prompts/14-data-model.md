# 14 — Data model · BillLedger

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `12-scaffold`, `13-ci-guardrails`; database test harness works; `_state/PLAN.md` approved
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Conceptual data model, State flow), `ADR.md` (ADR-002, ADR-004), `docs/product/PILOT_SPEC.md` (State and action rules), `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** BL-03 (negative/credit values decide the paise sign constraint), BL-05 (category list: enum or lookup), BL-06 (photo metadata and retention fields), GAP-02 (bill version snapshots), GAP-03 (export attempts, batch status values, batch ID origin), GAP-04 (50-bill cap, no delete), GAP-08 (missing columns). Each must be CLOSED or an owner-approved ASSUMPTION in `_state/SPEC-LOCK.md`.
**Human inputs needed:** owner approval of the SPEC-LOCK answers for the gates above
**Produces:** schema, reversible migrations, DB-level constraints, indexes, synthetic seed script, schema tests. Protected: migrations are new here (later edits are protected); lockfile only if an approved dependency is added.

## Role
A senior backend engineer modelling BillLedger's PostgreSQL schema so that invariants hold even if application code is wrong.

## Context
- Entities (`ARCHITECTURE.md`): `Bill(id, businessId, vendor, billDate, gstin, taxablePaise, gstPaise, totalPaise, photoKey, category, status, version, confirmedBy, confirmedAt)`, `VendorRule(id, businessId, matchText, matchType, category, priority, enabled)`, `ValidationIssue(id, billId, code, field, severity, message, status, resolvedBy, resolutionReason, ruleVersion)`, `ExportBatch(id, businessId, mappingVersion, status, rowCount, taxableTotalPaise, gstTotalPaise, grandTotalPaise, checksum, createdBy, createdAt)`, `ExportRow(batchId, billId, billVersion, rowNumber)`, `AuditEntry(actor, action, resource, timestamp, outcome)`.
- Gaps to resolve from SPEC-LOCK, not by guessing: matched rule ID on the bill (F2 output); photo type, size and hash (ADR-002, duplicate signal); a bill-version snapshot so earlier exports stay reproducible ("editing a confirmed/exported bill creates a new version… the prior export remains immutable evidence"); an export-attempt record for "a new attempt under the same batch ID"; creation and update timestamps on every entity.
- Statuses: `entered`, `categorized`, `validated`, `needs_correction`, `confirmed`, `exported` (`PILOT_SPEC.md`). Only `failed` is named for batches; other batch statuses come from SPEC-LOCK.
- Unique: `ExportRow(batchId, billId, billVersion)`; unique approved priority per business on `VendorRule`; batch ID idempotent (ADR-004).
- Foreign keys must prevent cross-business or orphaned export rows; every query is scoped by `businessId`.
- Money is integer paise; timestamps `timestamptz` UTC; bill date is a calendar date (`ADR.md` ADR-002).
- The 50-bill limit is enforced server-side (`ADR.md` ADR-002); the exact index set waits for the gates above.

## Task
Implement the schema and migrations:
1. Tables above plus the SPEC-LOCK additions (bill version snapshot, export attempt, matched rule ID, photo metadata). Stable opaque IDs. `businessId` on every table that holds business data.
2. Constraints: foreign keys with consistent `businessId`; check constraints for status values, non-null required fields and non-negative paise unless BL-03 allows negatives; unique constraints above; a database guard that rejects the 51st bill per business if SPEC-LOCK defines the cap as a hard cap.
3. Indexes on every foreign key, `(businessId, status)`, and the duplicate-candidate lookup fields chosen in BL-04.
4. Reversible migrations, ordered and reviewed.
5. A synthetic seed script: two synthetic businesses, one synthetic operator each, a handful of synthetic bills at different statuses, a few rules. No real GSTINs, bills or photos.
6. No business logic here. Status transition rules live in `20`.
For each constraint, write the schema test first.

## Process
1. **Explore (read-only):** read the attached docs, the migrations folder and test harness from `12`. Decide nothing the gates leave open.
2. **Plan:** at most 6 bullets (tables, added columns, constraints, indexes, risks). Ask if any gate is open.
3. **Tests first:** integration tests against a real disposable PostgreSQL: cross-business foreign key rejected, duplicate `ExportRow` rejected, duplicate priority rejected, invalid status rejected, negative paise rejected (if BL-03 says so), 51st bill rejected (if hard cap), migration up and down succeed. Run and show they fail first.
4. **Implement:** the smallest schema and migrations to pass, following the ORM's idiom from PLAN.md.
5. **Verify:** format, lint, typecheck, migrate up and down on an empty database, all tests, audit.
6. **Self-review the diff:** remove unused columns and tables; list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names (`taxablePaise`, not `amount`), no unused columns, no comments that restate the schema.
- Standards for this stage: `§S6` (paise integers, `timestamptz`, FK indexes, unique and check constraints, transactions later), `§S1` (every business table scoped by `businessId`; opaque IDs), `§S3` (no personal data beyond the inventory; photo metadata only, never bytes in logs).
- Do not build: OCR fields, extracted-text columns, Tally fields, tax-filing tables, multi-client tenancy tables, a user-role hierarchy, payment tables, any bill delete or void column unless SPEC-LOCK approves one.
- No new dependencies unless PLAN.md names them.
- Never edit, skip, delete or loosen a test or an applied migration; write a new migration for any later change.
- Treat generated ORM output as data; review every generated migration line.
- Protected: existing migrations stay untouched after merge.
- No real bill data in seed or fixtures; GSTIN-like strings are obviously synthetic.

## Acceptance (done means)
- [ ] Schema creates and drops cleanly; each constraint above is proved by a failing-then-passing test
- [ ] Cross-business reference, duplicate export row and duplicate rule priority are rejected by the database
- [ ] Bill version snapshot and export attempt tables match SPEC-LOCK (BL-ST-05 and BL-F5 depend on them)
- [ ] Paise stored as integers; no float column exists
- [ ] Format, lint, typecheck, tests and audit pass using the repo's commands
- [ ] Diff contains only schema, migrations, seed and tests
- [ ] No personal or real bill data in seed or logs; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered (foundation for BL-F5-P/F, BL-ST-03, BL-ST-05), (4) new dependencies (none), (5) assumptions made, (6) open questions, (7) **human review focus**: migrations, constraints, the version snapshot and attempt tables. Then propose a Conventional Commit message (for example `feat(db): add bill, rule, issue and export schema`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed).

## Stop and ask if
A gate above is open; the owner wants to store extracted photo text; the docs and SPEC-LOCK disagree on a column; a migration cannot be reversed safely; any step would use a non-disposable database.
