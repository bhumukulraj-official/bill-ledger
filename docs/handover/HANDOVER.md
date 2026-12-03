# Handover — BillLedger

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹32,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F5 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for entry, rules, validation/exceptions, confirmation and export batch |
| Live/staging application | Not deployed | HTTPS URL, operator access owner and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private photo/export storage | Not configured | Access policy, retention and operator-only download evidence |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no live OCR/Tally provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named accountant/owner signatory and approval date |

## Product-specific artifacts to verify

- Representative 50-bill register with vendor rules and category versions.
- Validation/exception evidence for invalid GSTIN, arithmetic/rounding mismatch, duplicate bill and correction/re-check history.
- Operator-only confirmation evidence; worker cannot confirm or resolve its own exceptions.
- Export batch containing CSV, checksum, row count, taxable/GST/grand totals and error/summary report, tied to exact bill versions.
- Safe re-export evidence: same batch ID produces the same rows/checksum and no duplicate rows.
- Private reference-photo access and retention evidence; no OCR or extracted-data claim.

## Open integration/compliance gates

- BL-01: CSV/Tally columns, encoding, date format and sample — Client accountant — **Open — blocker**.
- BL-02: GSTIN requirement and accepted format checks — Client accountant — **Open — blocker**.
- BL-03: tax rounding tolerance and credit-note/negative treatment — Client accountant — **Open — blocker**.
- BL-04: duplicate rule, normalized fields and override owner — Client owner + accountant — **Open — blocker**.
- BL-05: category list, rule priority and initial vendor rules — Client accountant — **Open — blocker**.
- BL-06: photo types/size, retention and storage location — Client owner — **Open — blocker**.
- BL-07: validation/exception workflow and verifiable export batch included — Studio lead + Client owner — **Resolved for this pilot**.
- BL-08: named acceptance signatory and 50-bill fixture — Client owner — **Open — blocker**.
- BL-09: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, validation/mapping versions, synthetic fixtures, export samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies entry, validation, export, re-export and isolated restore. Confirm bill/photo export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F5 pass/fail records, fixture IDs, rule/mapping versions, export checksum, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed BillLedger pilot for SMB / CA Firm**. Do not call it built, GST-compliant or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed financial data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm CSV mapping, GSTIN/rounding/duplicate rules, photo retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
