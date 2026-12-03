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
The operator types GST fields, optionally attaches a photo, applies a vendor category rule, and exports CSV.

## Requirements
- **F1:** Enter up to 50 bills: vendor, date, GSTIN, taxable value, GST, and total. A photo may be attached for reference.
- **F2:** Apply a category when the vendor name matches a rule the operator saved.
- **F3:** Require the operator to confirm the row before export.
- **F4:** Export confirmed rows to CSV.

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
