# Request — BillLedger

Planning record for the studio seed. This is the job a client would submit. No Nestlancer client account is attached yet.

- Repo name: `bill-ledger`
- Source pack: `nestlancer-documentation/projects/23-expenselens`
- Request category: `webDevelopment`
- Intended buyer: SMB / CA Firm

## Title
BillLedger - GST Bill Register

## What was asked
Bill photos sit in a chat thread, so GST fields are retyped late and with mistakes. The original business claims are supplied assumptions, not independently validated market statistics.

## Build concept
The operator types GST fields, optionally attaches a private reference photo, applies a vendor category rule, resolves validation/duplicate exceptions, confirms valid rows and exports a checksum-verified CSV batch.

## Requirements
- **F1:** Enter up to 50 bills with the approved GST fields and an optional private reference photo.
- **F2:** Apply an operator-saved, ordered vendor-category rule; no match stays uncategorized.
- **F3:** Validate required fields, GSTIN format, tax arithmetic/rounding and likely duplicates; provide an exception queue, correction and revalidation.
- **F4:** Require operator confirmation for valid rows and return edited confirmed rows for revalidation.
- **F5:** Export confirmed rows to the approved CSV with batch ID, mapping version, row count, control totals, checksum and idempotent re-export.

## Budget the request would carry
- Proposed: ₹32,000
- Same amount in paise for `POST /requests`: 3200000
- Currency: INR
- Flexible: no, until a client negotiates
- Deadline: not set

## Still open before seed
- Nestlancer client account (name, email, company)
- Preferred start date and deadline
- Whether budget min/max should differ from the proposed total
