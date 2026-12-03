# Product requirements — BillLedger

Status: proposed for client confirmation. Budget envelope: ₹32,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need

Bill photos sit in a chat thread, so GST fields are retyped late and with mistakes. The pilot must reduce correction and review effort without pretending to read the photo or provide tax advice.

## Users and intended result

- **Business owner/accountant (Operator):** SMB / CA Firm; enters bills, manages rules, corrects exceptions, confirms valid rows and exports batches.
- **Worker/service:** validates and renders exports but cannot confirm bills or resolve exceptions.
- **Public/end users:** no access and no public signup. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Enter up to 50 bills: vendor, date, GSTIN, taxable value, GST and total, with an optional private reference photo.
2. **F2:** Apply a category when the vendor name matches an operator-saved, ordered rule; no match stays uncategorized.
3. **F3:** Validate required fields, GSTIN format, tax arithmetic/rounding and likely duplicates; show an exception queue and let the operator correct and revalidate.
4. **F4:** Require the operator to confirm each valid row; editing a confirmed row returns it for revalidation.
5. **F5:** Export confirmed rows to the client-approved CSV with an export batch, row count, control totals, checksum and safe idempotent re-export.

## Main user journey

The operator enters a bill and optional photo, sees the proposed category, and runs deterministic validation. A clean bill becomes ready to confirm; an invalid or likely duplicate bill shows the exact issue and remains blocked until the operator corrects it or records a reasoned override. The operator confirms valid rows, selects the approved CSV mapping and exports a batch. The batch shows row count, control totals and checksum; a failed export remains retryable without changing confirmed bills. A failed save, validation or export stays visible for retry.

Domain lifecycle proposal: `entered → categorized → validated → confirmed → exported`, with `needs_correction` and failed-export branches.

## Acceptance and success evidence

- Demonstrate F1–F5 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md` and retain sanitized evidence in the handover checklist.
- Prove invalid GSTIN, mismatched totals, likely duplicate, permission failure, failed validation and failed export before go-live. Unconfirmed or exception rows must not appear in CSV.
- Prove rupee/paise integrity through save/read/export and prove that retrying one batch does not duplicate rows.
- No unsupported claims of OCR, government GST validation, tax compliance, Tally compatibility or saved time. Agree numeric targets using a client-approved representative register before acceptance.

## Dependencies and launch constraints

- The client supplies the CSV/Tally mapping, GSTIN/rounding/duplicate policy, approved categories, initial rules and representative synthetic bills (`PILOT_SPEC.md` §3).
- The operator types every amount. Software does not read the photo. OCR, model extraction, guaranteed GST validation, direct Tally writeback, unlimited bills and tax filing are excluded.
- Validation and duplicate checks are review aids, not legal/tax advice.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged operator access, private photo storage, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable primary screens. Baseline workload is one business and 50 bills, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. BL-01 through BL-06 and BL-08 are unresolved build/acceptance blockers; BL-09 is a commercial gate. BL-07 records the resolved decision to include validation/exception handling and a verifiable export batch at ₹32,000.
