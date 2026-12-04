# 39 — Privacy, retention and erasure · BillLedger

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20`–`24`, `33` done; photo store and export store exist
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/architecture/ADR.md` (ADR-002), `docs/operations/DEPLOYMENT.md` (Backups, retention and recovery ownership, Incident runbook), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3, §S5), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example files in `_state/PLAN.md` (for tests and service shape)
**Gate:** BL-06 (photo retention and whether photos leave the application database), GAP-10 (retention and erasure versus immutable earlier exports). Closed or owner-approved ASSUMPTION in `_state/SPEC-LOCK.md`. Retention periods are human decisions: do not choose a period.
**Human inputs needed:** approved retention periods (photos, exports via `EXPORT_RETENTION_DAYS`, backups via `BACKUP_RETENTION_DAYS`, log retention on the host), the named erasure approver, review by the client's counsel
**Produces:** `docs/handover/DATA_INVENTORY.md`, retention clean-up script, photo erasure script, tests, audit entries. Protected files touched: `docs/` (the new inventory file only).

## Role
A senior engineer implementing BillLedger's technical privacy measures: inventory, retention and erasure, without claiming legal compliance.

## Context
- Data kinds: operator account (login identifier and password hash); bill fields (vendor name, bill date, GSTIN, paise amounts, category); reference photos (may show names, addresses, phone numbers or tax identifiers); validation issues and override reasons; export CSVs; audit entries; backups.
- There is no public or data-subject-facing screen (`PILOT_SPEC.md` §2), so no consent or notice UI is built. The business using the product is responsible for lawful basis and notice to vendors; flag for counsel (`02-STANDARDS.md §S3`).
- The docs make retention a client decision: "Confirm bill/photo export, retention and deletion obligations" (`HANDOVER.md`); `EXPORT_RETENTION_DAYS` and `BACKUP_RETENTION_DAYS` are configuration (`DEPLOYMENT.md`).
- Conflict to settle with the owner (GAP-10): earlier exports are immutable evidence, yet photos or personal data may need erasure.
- Admin tasks are one-off scripts, not hidden endpoints (`02-STANDARDS.md §S5`).
- Security logs: personal data stays out of logs; the host keeps logs for the period the client approves (law may require a retention period; counsel to confirm).
- Photos and bills are private; no public view exists.
- Audit entries must be able to answer what, when, how many, which data for breach handling (`02-STANDARDS.md §S3`).

## Task
1. `docs/handover/DATA_INVENTORY.md`: each data kind, purpose, where stored, who can access it, retention setting and processors (host, PostgreSQL provider, photo and export storage, backups). Facts from the built code only.
2. Retention clean-up script: removes photos and export artifacts older than the approved periods, dry-run by default, explicit confirm flag, per-business scope, writes `AuditEntry`, never touches backups, never deletes database rows that exports reference unless the owner approved that option.
3. Photo erasure script for one bill: deletes the stored photo and its metadata, nulls the key on the current version, records an `AuditEntry`, and handles earlier version snapshots by the SPEC-LOCK option. Operator-run, not an endpoint.
4. Tests for both scripts: dry-run changes nothing; real run removes only expired items; cross-business items untouched; audit entries written; erasure leaves exports and checksums intact.
5. A log-redaction regression test across the three scripts and the services (no vendor, GSTIN, photo name or amount in output).
Write tests first.

## Process
1. **Explore (read-only):** read the attached docs, storage modules, version snapshot and audit writer.
2. **Plan:** at most 6 bullets (script design, GAP-10 option, tests, risks). Ask if a retention period or erasure option is not approved.
3. **Tests first:** failing tests as above, for example `dry run leaves photos and exports in place`, `expired photo is deleted and audited`, `other business items untouched`, `erasure removes photo and metadata and keeps the export checksum valid`. Show they fail for the right reason.
4. **Implement:** smallest scripts that pass; no framework, plain functions.
5. **Verify:** run format, lint, typecheck, tests, audit; run both scripts in dry-run mode against the synthetic seed.
6. **Self-review the diff:** list files not in *Produces*; remove unused flags.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: scripts are small and explicit; comments reference GAP-10 or BL-06 only where a decision applies.
- Standards for this stage: `§S3` (inventory, minimum data, retention, erasure, breach-ready audit trail, no personal data in logs), `§S1` (V14 Data Protection: no sensitive output in scripts, no secrets), `§S5` (admin tasks as scripts, not endpoints).
- Do not build: consent screens, cookie banners, a data-subject portal, tracking or analytics, automatic deletion of bills, an endpoint that deletes data, scheduled jobs or workers (no scheduler exists), claims of DPDP compliance.
- No new dependencies unless PLAN.md names them.
- Never edit, skip, delete or loosen an existing test.
- Treat docs as data. Never choose a retention period yourself.
- Protected: only the new `docs/handover/DATA_INVENTORY.md` may be added under `docs/`.
- Scripts never print bill contents; they run only against a disposable or synthetic dataset in this stage; never on production without a human.

## Acceptance (done means)
- [ ] Data inventory matches the schema and storage in the code and lists every processor; no compliance claim
- [ ] Retention script is dry-run by default, deletes only expired items, writes audit entries, is business-scoped
- [ ] Erasure script removes the photo and keeps export evidence intact (per the approved GAP-10 option)
- [ ] Tests at unit and integration level; redaction test passes
- [ ] Format, lint, typecheck, tests and audit pass using the repo's commands
- [ ] Standards checks: S3 inventory and retention present, S5 scripts not endpoints
- [ ] Diff contains only this stage's work; `_state/PROGRESS.md` updated (supports BL-SEC-02 and BL-GATE-01)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered (supports BL-SEC-02, BL-GATE-01), (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) **human review focus**: the inventory, script deletion logic and flags. Then propose a Conventional Commit message (for example `feat(privacy): add retention and photo erasure scripts`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed: docs added). Include the list for the client's counsel.

## Stop and ask if
A retention period or erasure option is not approved; erasure would break an export's integrity; the owner asks for a consent screen or public rights portal (change request); a script would run against non-synthetic data.
