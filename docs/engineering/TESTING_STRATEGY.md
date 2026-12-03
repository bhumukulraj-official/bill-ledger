# Testing and acceptance — BillLedger

Status: **cases defined; execution not yet recorded**. Use client-approved synthetic bills and the approved CSV mapping. Every case needs a fixture, environment, result, timestamp, reviewer and sanitized evidence before the release gate can pass.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| BL-F1-P / BL-F1-F | Enter bills | **Pass:** an approved bill with all required fields saves in `entered`; an allowed photo is private and linked; money reads back in the same rupees/paise. | **Fail:** missing vendor/date/amount, invalid date, disallowed/oversize photo or cross-business ID is rejected with field-level errors and no confirmable bill. Anonymous create/read is denied. |
| BL-F2-P / BL-F2-F | Apply vendor category | **Pass:** an active ordered rule proposes the expected category and records the rule ID; no matching rule leaves the bill honestly uncategorized. | **Fail:** empty match text or an unapproved category cannot activate; conflicting rules follow the approved priority deterministically; a non-operator cannot edit/reorder rules. |
| BL-F3-P / BL-F3-F | Validate and correct exceptions | **Pass:** a clean bill becomes `validated`; an arithmetic mismatch, invalid GSTIN or likely duplicate becomes `needs_correction` with a specific issue; operator correction and revalidation clears it. | **Fail:** unknown validation-service failure leaves the bill unconfirmed; an override without a reason is rejected; worker cannot resolve an issue; editing a confirmed bill returns it for revalidation. |
| BL-F4-P / BL-F4-F | Confirm valid rows | **Pass:** the operator confirms a currently valid bill and the actor/timestamp is recorded. | **Fail:** a bill with an open issue, stale version or concurrent edit cannot be confirmed; worker/anonymous confirmation is denied; unconfirmed rows cannot enter an export. |
| BL-F5-P / BL-F5-F | Export verifiable batch | **Pass:** confirmed rows produce the approved CSV and an `ExportBatch` with row count, control totals and checksum; retrying the same batch ID produces the same logical rows without duplicates. | **Fail:** no confirmed rows gives a true empty state; mapping/render/storage failure leaves a retryable failed batch and does not alter confirmed bills; cross-business or anonymous export is denied. |

## State, calculation and retry checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including `needs_correction`, failed export and edit-after-export versioning.
- Test taxable + GST = total at the approved rounding boundary, zero values, credit/negative values if approved, and a deliberate 100x paise/rupee check through save/read/export.
- Send the same export request twice, then crash after batch persistence but before download; confirm one logical batch and no duplicate CSV rows.
- Confirm the batch control totals equal the sum of included confirmed rows and that excluded/exception rows are counted in the summary.
- Verify a mapping or validation-rule version change does not rewrite an earlier export.

## Security and operational checks

- Anonymous users and user A cannot read/update user B or another business's bills, rules, photos or exports.
- Photos are private, type/size checked and absent from public URLs and logs; exports contain no photo bytes or internal secret.
- Input limits cover long vendor names, malformed GSTIN, HTML/script in text fields, oversized photos and invalid dates.
- Staging deployment, backup restore and one representative bill/export verification are recorded before M3. No production data is used without written approval.

## Release gate / evidence register

No unresolved critical/high security or data-loss defect is accepted. The business owner approves F1–F5, the validation/rounding/duplicate policy, the CSV mapping and the exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Validation evidence | Rule version, issue codes, correction/override actor and reason |
| Export evidence | Batch ID, mapping version, row count, control totals, checksum and sanitized CSV sample |
| Handover | Accepted limitations, retention/backup owner and client signatory |
