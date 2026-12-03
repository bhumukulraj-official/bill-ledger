# Pilot specification — BillLedger

Status: **Proposed for client confirmation**. Price: **₹32,000**. Buyer: SMB / CA Firm. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Bill photos and GST details arrive through chat, then are retyped late and with mistakes. The buyer is the owner/accountant at an SMB or a CA firm serving that SMB. The buyer pays the studio **₹32,000**; tax treatment is unconfirmed. The client pays hosting, storage, OCR/AI if ever added, and other provider fees directly.

### Current workflow and cost baseline

Today bills arrive as chat photos and are retyped into a register or accounting export, with the owner/accountant correcting GST and duplicate errors later. Cost sits in data-entry and review time, rework and delayed books. Before M1, confirm bills per period, minutes per bill, correction/rework frequency and the current CA/tool spend for the 50-bill boundary; no numeric saving is claimed.

### Jobs to be done

1. Enter up to 50 bills with the GST fields and an optional reference photo.
2. Apply an operator-saved vendor category rule.
3. Catch missing/invalid fields, tax arithmetic mismatches and likely duplicates before confirmation.
4. Confirm only valid rows and export them with a verifiable batch record.

### Client-showable outcome

The client can show a reviewed GST register: each exported row was valid and operator-confirmed, every exception has a visible reason and correction history, and the CSV belongs to a batch with row count, control totals and checksum. Re-exporting the same confirmed batch does not silently change or duplicate it.

### Constraints and assumptions

- One business, one operator, up to 50 bills per pilot register, one CSV format and one export batch history. No OCR, model extraction, direct Tally writeback, tax filing or guaranteed GST compliance.
- The operator types every amount; a photo is reference only. GSTIN format checks and arithmetic checks are aids, not government validation or tax advice.
- The client supplies the CSV/Tally column specification, GSTIN/validation expectations, tax rounding rule, category rules and representative synthetic bills.
- Success means F1–F5 pass, invalid/duplicate rows cannot be exported, the batch control totals match the confirmed rows, and the named client signatory accepts the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Operator:** the only human role. May enter/edit bills, manage vendor rules, correct exceptions, confirm valid rows, export batches and read history.
- **Worker/service:** may run validation and create export artifacts; it cannot confirm a bill or mark an exception resolved without an operator action.
- **Public/anonymous:** no access and no public signup.

### F1 — Enter bills

- **Actor:** Operator.
- **Input:** vendor, bill date, GSTIN, taxable value, GST, total, optional category and optional reference photo.
- **Output:** saved bill in `entered` state and a thumbnail/reference link when a photo is attached.
- **Validation:** required fields and length limits; date not in an unapproved future period; GSTIN format when supplied; money stored as integer paise; photo type/size allowlist. Taxable/GST/total arithmetic is checked in F3, not silently corrected here.
- **Empty state:** an empty register shows an “add first bill” action and no export action.
- **Error state:** invalid input or failed photo upload preserves the entered values, shows field-level errors and does not create a confirmable bill.
- **Permission failure:** anonymous or non-operator create/read/update is denied; another business's bill ID cannot be accessed.

### F2 — Apply a vendor category rule

- **Actor:** Operator saves rules; worker proposes a category when a bill is saved or revalidated.
- **Input:** ordered rules with match text, match type and category; bill vendor name.
- **Output:** proposed category and the matched rule ID on the bill.
- **Validation:** match text is non-empty and length-limited; rule order is deterministic; category must be in the client-approved list.
- **Empty state:** no rules means “uncategorized”, not an error and not a fabricated category.
- **Error state:** conflicting rules use the first approved priority and record that choice; an invalid rule cannot be activated.
- **Permission failure:** only the operator can create/edit/reorder rules; rule changes are audited.

### F3 — Validate and correct exceptions

- **Actor:** worker validates; Operator corrects and requests revalidation.
- **Input:** bill fields, photo metadata, vendor rules, existing bills and the client-approved validation/rounding policy.
- **Output:** `validated` when all checks pass, otherwise `needs_correction` with one or more `ValidationIssue` records (field, code, message, severity).
- **Validation:** GSTIN format where required; required fields; taxable + GST = total under the approved rounding tolerance; date/period rules; likely duplicate on normalized vendor + bill date + total, with GSTIN/photo hash as supporting signals. A duplicate warning blocks confirmation until the operator marks it reviewed.
- **Empty state:** no issues shows a clear “ready to confirm” result.
- **Error state:** validation service failure leaves the bill unconfirmed and retryable; it never converts an unknown result into valid.
- **Permission failure:** only the operator may edit a bill, resolve an issue or override a duplicate warning; overrides require a reason and are audited.

### F4 — Confirm valid rows

- **Actor:** Operator.
- **Input:** a `validated` bill and confirmation action.
- **Output:** `confirmed` bill with actor and timestamp.
- **Validation:** only currently valid bills can be confirmed; editing a confirmed bill returns it to `entered`/`needs_correction` and requires revalidation and reconfirmation.
- **Empty state:** no validated bills means confirmation and export are unavailable.
- **Error state:** a stale version or concurrent edit is rejected and reloaded; the operator cannot confirm an outdated screen.
- **Permission failure:** worker/service cannot confirm; anonymous/non-operator confirmation is denied.

### F5 — Export a verifiable batch

- **Actor:** Operator; worker renders the artifact.
- **Input:** one or more confirmed bills, the client-approved CSV mapping and export action.
- **Output:** CSV plus `ExportBatch` containing batch ID, mapping version, row count, taxable/GST/total control totals, checksum, creator and timestamp.
- **Validation:** every row must still be confirmed and valid; unconfirmed/exception rows are excluded and counted in the summary; the same batch ID is idempotent.
- **Empty state:** no confirmed rows produces no file and a clear empty state.
- **Error state:** mapping/render/storage failure leaves bills confirmed but export `failed` and retryable; a later successful retry uses a new attempt under the same batch ID without duplicate rows.
- **Permission failure:** only the operator may export; anonymous/non-operator and cross-business export are denied.

### State and action rules

`entered → categorized → validated → confirmed → exported`

- Save with a matching rule: `entered → categorized`; without a rule the bill remains `entered` with “uncategorized” and can still be validated.
- Successful validation: `entered|categorized → validated`; any blocking issue: `entered|categorized → needs_correction`.
- Operator correction and revalidation: `needs_correction → entered|categorized`.
- Operator confirmation: `validated → confirmed`.
- Successful batch creation: `confirmed → exported`; failed export leaves the bill `confirmed` and the batch `failed`.
- Editing a confirmed/exported bill creates a new version and returns it to `entered`; the prior export remains immutable evidence.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| BL-01 | CSV/Tally columns, encoding, date format and sample file | Client accountant | **Open — blocker** | Blocks F5 and M1 |
| BL-02 | GSTIN requirement by vendor type and accepted format checks | Client accountant | **Open — blocker** | Blocks F3 |
| BL-03 | Tax rounding tolerance and treatment of credit notes/negative values | Client accountant | **Open — blocker** | Blocks F3/F5 control totals |
| BL-04 | Duplicate rule, normalized fields and who may override | Client owner + accountant | **Open — blocker** | Blocks F3/F4 |
| BL-05 | Approved category list, rule priority and initial vendor rules | Client accountant | **Open — blocker** | Blocks F2/F3 |
| BL-06 | Photo types/size, retention and whether photos leave the app database | Client owner | **Open — blocker** | Blocks F1/security acceptance |
| BL-07 | Validation/exception workflow and verifiable export batch are included at ₹32,000 | Studio lead + Client owner | **Resolved for this pilot** | Added to PRD/SCOPE; OCR/Tally writeback remain excluded |
| BL-08 | Named acceptance signatory and representative 50-bill fixture | Client owner | **Open — blocker** | Blocks M2/M3 |
| BL-09 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved mapping, validation, duplicate, retention and acceptance-owner items must be closed before a development prompt is treated as build-ready.
