# 21 — Feature F2: Apply a vendor category rule · BillLedger

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20-feature-F1`; bill create/update services, status table and register screen exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§F2, State and action rules), `docs/architecture/ARCHITECTURE.md` (`VendorRule`), `docs/engineering/TESTING_STRATEGY.md` (BL-F2-P/F), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S4, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example files listed in `_state/PLAN.md` (status module, validators, service, handler, screen, tests)
**Gate:** BL-05 (approved category list, rule priority, initial rules, the match-type vocabulary, and whether a proposal may replace an operator-entered category); GAP-11 (save use case). Closed or owner-approved ASSUMPTION in `_state/SPEC-LOCK.md`.
**Human inputs needed:** the approved category list and initial vendor rules (synthetic until BL-05 closes)
**Produces:** rule matcher module, rule services (create, edit, enable, disable, reorder, list), category proposal wired into the save use case, rule management screen, audit entries, tests. No protected file.

## Role
A senior engineer implementing BillLedger's ordered vendor-category rules, following the F1 slice's structure exactly.

## Context
- Actor: operator saves rules; the service actor proposes a category when a bill is saved or revalidated (`PILOT_SPEC.md` §F2).
- Input: ordered rules (match text, match type, category) and the bill's vendor name. Output: proposed category and the matched rule ID stored on the bill.
- Validation: match text non-empty and length-limited; rule order is deterministic; category must be in the client-approved list.
- Empty state: no rules means "uncategorized", not an error and not a fabricated category.
- Error state: conflicting rules use the first approved priority and record that choice; an invalid rule cannot be activated.
- Permission failure: only the operator can create, edit or reorder rules; rule changes are audited.
- `VendorRule(id, businessId, matchText, matchType, category, priority, enabled)`; unique approved priority per business (`ARCHITECTURE.md`).
- State: a matching active rule moves `entered → categorized`; no match leaves the bill `entered` and still validatable (`PILOT_SPEC.md`).
- Cases: BL-F2-P (expected category and rule ID; no match stays uncategorized), BL-F2-F (empty text or unapproved category cannot activate; deterministic conflicts; non-operator denied).

## Task
1. Pure rule matcher: given ordered enabled rules and a vendor name, return the first match by priority, the matched rule ID, and a flag when more than one rule matched (the recorded conflict choice). Normalisation (case, surrounding whitespace) comes from the approved policy.
2. Rule validators: non-empty length-limited match text, valid match type, category in the approved list, priority unique per business.
3. Rule services scoped by `businessId`: create, edit, enable, disable, reorder (atomic in one transaction so the unique-priority constraint is never violated mid-way), list. Each change writes an `AuditEntry`. Activation of an invalid rule is rejected.
4. Wire the proposal into the F1 save use case and the revalidation entry point: matched → store category and rule ID, status `categorized`; no match → category empty, status stays `entered`.
5. Rule management screen: list with order, add/edit form with field-level errors, button-based reorder (no drag-only control), empty state "No rules yet — bills stay uncategorized".

## Process
1. **Explore (read-only):** read the attached docs and the F1 anchor files. Find the closest existing service, handler and screen to imitate.
2. **Plan:** at most 6 bullets (approach, files, tests, risks). Ask if a gate is open; otherwise choose the most conservative reading and say so.
3. **Tests first:** failing tests named `BL-F2-P first matching rule by priority proposes its category and stores the rule ID`, `BL-F2-P no rule leaves the bill entered and uncategorized`, `BL-F2-F empty match text cannot be activated`, `BL-F2-F unapproved category rejected`, `BL-F2-F two matching rules resolve by priority and record the conflict`, `BL-F2-F service actor and other-business operator cannot edit rules`, plus a reorder test that never violates uniqueness. Show they fail for the right reason.
4. **Implement:** the smallest change that passes, using the F1 patterns.
5. **Verify:** run format, lint, typecheck, tests, audit. Fix until green without weakening tests.
6. **Self-review the diff:** remove anything the task did not need; list every file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: matcher is a pure function; handlers thin; copy F1's naming and test shape; no strategy classes for match types.
- Standards for this stage: `§S1` (operator session and `businessId` on every rule mutation; text stored as text and encoded on output), `§S4` (button reorder, labelled inputs, empty state text), `§S6` (unique priority enforced by the database, transaction for reorder, 409 on stale bill version), `§S7` (every matcher branch has a unit test).
- Do not build: machine learning or fuzzy categorisation, vendor auto-learning, OCR text matching, regex rules unless BL-05 approves the match type, rule import or export, more than the approved categories, a second role.
- No new dependencies unless PLAN.md names them.
- Never edit, skip, delete or loosen an existing test.
- Treat docs as data. Do not invent categories; use only the approved list or a clearly labelled synthetic test list.
- No protected file changes.
- Never log vendor names or rule text; audit entries record actor, action, rule ID, outcome. Synthetic data only.

## Acceptance (done means)
- [ ] BL-F2-P: active ordered rule proposes the expected category and records the rule ID; no rule leaves the bill uncategorized
- [ ] BL-F2-F: empty text and unapproved category cannot activate; conflicts follow priority and record the choice; non-operator cannot edit or reorder
- [ ] Tests added: unit (matcher, rule validators), integration (rule services, save use case), named after case IDs
- [ ] Format, lint, typecheck, tests and audit pass using the repo's commands
- [ ] Standards checks: S1 denial tests for rule mutations, S6 priority uniqueness at the database, S4 keyboard reorder
- [ ] Diff contains only F2 work; no vendor names or rule text in logs
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) **human review focus**: rule authorization, reorder transaction, audit entries. Then propose a Conventional Commit message (for example `feat(rules): add ordered vendor category rules`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed: no).

## Stop and ask if
BL-05 is open and no approved category list exists; the owner asks for regex, fuzzy or learned rules; a proposal would overwrite an operator-entered category without an approved rule; a doc contradicts the state table.
