# Cost — BillLedger

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹32,000
- Total in paise for payment APIs: 3200000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹6,400 | 640000 |
| Implement the approved pilot workflow | ₹17,600 | 1760000 |
| Acceptance tests and defect corrections | ₹4,800 | 480000 |
| Deployment instructions and handover | ₹3,200 | 320000 |
| **Total** | **₹32,000** | **3200000** |

## Payment schedule
- Advance, on accepted quote: ₹16,000 (1600000 paise)
- Final, on the agreed review gate: ₹16,000 (1600000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
OCR, model extraction, guaranteed GST validation, direct Tally writeback, unlimited bills, tax filing. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| BL-01 CSV/Tally columns, encoding, date format and sample | Client accountant | Open — blocker | M1; blocks export |
| BL-02 GSTIN requirement and format checks | Client accountant | Open — blocker | M1; blocks validation |
| BL-03 tax rounding and credit-note/negative treatment | Client accountant | Open — blocker | M1; blocks validation/control totals |
| BL-04 duplicate rule, normalized fields and override owner | Client owner + accountant | Open — blocker | M1; blocks exceptions/confirmation |
| BL-05 category list, rule priority and initial vendor rules | Client accountant | Open — blocker | M1; blocks categorization |
| BL-06 photo types/size, retention and storage location | Client owner | Open — blocker | M1; blocks photo/security acceptance |
| BL-08 named acceptance signatory and 50-bill fixture | Client owner | Open — blocker | M2/M3; blocks acceptance |
| BL-07 validation/exception workflow and verifiable export batch included at ₹32,000 | Studio lead + Client owner | Resolved for this pilot | Added to PRD/SCOPE; OCR/Tally writeback remain excluded |
| BL-09 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
