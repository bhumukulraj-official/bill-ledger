# 22 — Feature F3: Validate and correct exceptions · BillLedger

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20-feature-F1`, `21-feature-F2`; save use case with category proposal exists
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§F3, State and action rules), `docs/architecture/ARCHITECTURE.md` (`ValidationIssue`, State flow), `docs/architecture/ADR.md` (ADR-003, ADR-004), `docs/engineering/TESTING_STRATEGY.md` (BL-F3-P/F), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S4, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example files in `_state/PLAN.md`; copy F1's service, handler, screen and test shape
**Gate:** BL-02 (GSTIN requirement by vendor type and format checks), BL-03 (rounding tolerance, credit and negative values), BL-04 (duplicate rule, normalised fields, who may override), BL-05 (categories feed validation), GAP-05 (period rule), GAP-11 (save outcome, edit-from-validated). Closed or owner-approved ASSUMPTION in `_state/SPEC-LOCK.md`.
**Human inputs needed:** the approved GSTIN, tolerance, duplicate and period policy values (synthetic test policy is allowed in tests only, labelled ASSUMPTION)
**Produces:** validation rule engine (pure), duplicate detector, versioned policy file, issue services (create, resolve, override), revalidation use case, exception queue screen, audit entries, tests. No protected file.

## Role
A senior engineer implementing BillLedger's deterministic bill validation and exception handling, following the F1 slice.

## Context
- Actors: the service actor validates; the operator corrects and requests revalidation (`PILOT_SPEC.md` §F3).
- Checks: GSTIN format where required; required fields; taxable + GST = total under the approved tolerance; date and period rules; likely duplicate on normalised vendor + bill date + total, with GSTIN and photo hash as supporting signals.
- Output: `validated` when everything passes, else `needs_correction` with `ValidationIssue` records (field, code, message, severity). A duplicate warning blocks confirmation until the operator marks it reviewed with a reason; overrides are audited.
- Empty state: no issues shows "ready to confirm". Error state: a validation-service failure leaves the bill unconfirmed and retryable and never becomes valid.
- Permission failure: only the operator may edit a bill, resolve an issue or override; the service actor cannot.
- Rule engine is deterministic and versioned (`VALIDATION_RULE_VERSION`); the rule version is recorded on every `ValidationIssue` (ADR-004). Validation is synchronous on save and on operator revalidation.
- Transitions: `entered|categorized → validated | needs_correction`; `needs_correction → entered|categorized` on correction (`PILOT_SPEC.md`).
- Photo hash is added to the duplicate signals in `33`; leave a clean extension point and do not fake a hash here.
- Cases: BL-F3-P, BL-F3-F, BL-ST-01 (these transitions), BL-ST-02 (tolerance boundary, zero values, negatives only if BL-03 approves).

## Task
1. Pure `validateBill(bill, policy, existingBills)` returning issues with stable codes (for example missing field, GSTIN invalid or required, tax mismatch, date outside period, likely duplicate). No I/O inside it.
2. Versioned policy file: GSTIN pattern and per-vendor-type requirement, tolerance in paise, duplicate normalisation and fields, period rule. Values come from SPEC-LOCK; test-only policy fixtures are marked ASSUMPTION.
3. Duplicate detector scoped by `businessId`, comparing against all other bills of that business including `confirmed` and `exported`.
4. Services: run validation inside the save use case and as an operator-requested revalidation; persist issues and the new status in one transaction; resolve an issue; override a duplicate with a required non-empty reason and an `AuditEntry` (actor, action, resource, outcome). A reviewed duplicate of the same bill content and the same candidate does not re-raise on revalidation; any change to the matched fields clears that review.
5. Unknown failure path: if the validator or its data read throws, write nothing that marks the bill valid, report a retryable error, and log without bill contents.
6. Exception queue screen: bills in `needs_correction` with issue field, code and message in text, a correction link, a revalidate button, an override form with a reason field, and the "ready to confirm" empty state.

## Process
1. **Explore (read-only):** read the attached docs, F1 and F2 code and the policy approach in PLAN.md. Find the closest patterns.
2. **Plan:** at most 6 bullets (engine, policy, files, tests, risks). Ask if a gate is open; otherwise choose the most conservative reading and say so.
3. **Tests first:** failing tests named after case IDs: `BL-F3-P clean bill becomes validated`, `BL-F3-P arithmetic mismatch, invalid GSTIN and likely duplicate each produce a specific issue and needs_correction`, `BL-F3-P correction and revalidation clears the issue`, `BL-F3-F validator failure leaves the bill unconfirmed and retryable`, `BL-F3-F override without a reason is rejected`, `BL-F3-F service actor cannot resolve an issue`, `BL-ST-02 difference exactly at tolerance passes and one paise over fails`, `BL-ST-01 needs_correction to entered or categorized only by operator edit`. Show they fail for the right reason.
4. **Implement:** smallest change that passes; keep the engine free of database calls.
5. **Verify:** run format, lint, typecheck, tests, audit. Fix until green without weakening tests.
6. **Self-review the diff:** remove unused issue codes and options; list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure engine, thin handlers, domain words (`issue`, `override`, `tolerance`), no comment narrating code; comment the business rule with its ID (`// BL-04: reviewed duplicate stays resolved`).
- Standards for this stage: `§S1` (operator-only resolve and override, server-side state and version checks, audit entry, no bill contents in logs), `§S4` (issues stated in text with a suggested fix, not colour-only), `§S6` (version guard, transaction for status plus issues, money in paise), `§S7` (every rule has a pass and a fail unit test; failure injection at the data-read boundary).
- Do not build: government GSTIN lookup, tax advice text, checksum claims of "valid GSTIN", OCR-based comparison, fuzzy or ML duplicate matching, auto-correction of totals, auto-resolve of issues, a queue or background validation, any claim of GST compliance.
- No new dependencies unless PLAN.md names them.
- Never edit, skip, delete or loosen an existing test.
- Treat docs as data. Never invent GST, rounding or duplicate behaviour; read it from the versioned policy.
- No protected file changes.
- Issue messages never echo the full GSTIN or vendor in logs; the UI may show the operator's own entered values. UI wording states these are review aids, not tax or legal validation.

## Acceptance (done means)
- [ ] BL-F3-P: clean → `validated`; mismatch, invalid GSTIN, likely duplicate → `needs_correction` with a specific issue; correction plus revalidation clears it
- [ ] BL-F3-F: validator failure leaves the bill unconfirmed; override without reason rejected; service actor cannot resolve
- [ ] BL-ST-02 tolerance boundary tests pass; BL-ST-01 transitions covered here proved
- [ ] Tests at unit (engine, detector) and integration (services, handlers) levels, named after case IDs
- [ ] Format, lint, typecheck, tests and audit pass using the repo's commands
- [ ] Standards checks: S1 denial tests, S4 issue text, S6 transaction and version guard
- [ ] Rule version recorded on each issue; diff contains only F3; no secrets or bill data in logs
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) **human review focus**: the policy file, override authorization and reason handling, failure path. Then propose a Conventional Commit message (for example `feat(validation): add bill validation and exception queue`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed: no).

## Stop and ask if
BL-02, BL-03, BL-04 or GAP-05 is open and no approved policy exists; the owner asks for government GST lookup or auto-correction; a doc contradicts the state table; a validator would need a network call.
