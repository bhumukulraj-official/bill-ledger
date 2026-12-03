# Delivery — BillLedger

Nothing has been built, deployed, paid or accepted. Update this file when the work actually finishes, then mirror it into the studio seed.

Current description: proposed BillLedger pilot for SMB / CA Firm

## Delivery gates
| Gate | Evidence | Client approval | Status |
|---|---|---|---|
| M1 — scope feasibility | F1 inputs, sample data, access/permissions and provider sandbox success | Owner approves bounded scope and baseline fixtures | pending |
| M2 — reviewable pilot | Demonstrate F1–F5 and validation, exception, export-batch and failure handling on staging | Owner reviews artifacts and requests in-scope corrections | pending |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and sanitized export batch/checksum records | Named signatory records final acceptance | pending |

## Go / no-go
- The operator types every amount. Software does not read the photo.
- Unconfirmed or exception rows are excluded from CSV; the export batch must show matching control totals and checksum.
- Tally/CSV format must be supplied and tested by the client.
- Validation, duplicate and rounding policies must be approved before build; they are review aids, not tax/legal advice.

## Fill in after completion
- Repository URL:
- Deployment URL:
- Acceptance signatory:
- Acceptance date:
- Payments received (amount, date, reference):
- Final delivery file or link:

## Seed files to add when this job is real
- `requests/bill-ledger-req.json` — create, attach the brief, submit
- `quotes/bill-ledger-quote.json` — create and send the quote from the line items above
- `projects/bill-ledger-project.json` — only after the client accepts; the project is created by the quote-accepted event
- Record each installment when money is actually received. Leave milestones pending until that gate is approved.
