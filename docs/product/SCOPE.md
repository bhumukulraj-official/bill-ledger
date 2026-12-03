# Scope and commercial plan — BillLedger

**Approved scope and budget.** Price: **₹22,000**. Scope changes need a written change request.

## Included pilot
1. **F1:** Enter up to 50 bills: vendor, date, GSTIN, taxable value, GST, and total. A photo may be attached for reference.
2. **F2:** Apply a category when the vendor name matches a rule the operator saved.
3. **F3:** Require the operator to confirm the row before export.
4. **F4:** Export confirmed rows to CSV.

One business, one operator unless a requirement explicitly needs branch/staff/end-user roles; one production environment; only the connectors and limits stated above. Where SCOPE differs from the broad portfolio tagline, this bounded pilot governs the proposal.

## Explicitly excluded / later phase
OCR, model extraction, guaranteed GST validation, direct Tally writeback, unlimited bills, tax filing. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation
| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹4,400 |
| Implement the approved pilot workflow | ₹12,100 |
| Acceptance tests and defect corrections | ₹3,300 |
| Deployment instructions and handover | ₹2,200 |
| **Total** | **₹22,000** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are **excluded provisionally and paid directly by the client**. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates
| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | F1 inputs, sample data, access/permissions and provider sandbox success | Owner approves bounded scope and baseline fixtures |
| M2 — reviewable pilot | Demonstrate F1–F4 and failure handling on staging | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions and restore evidence | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹11,000 upon accepted quote/agreement; 50% ₹11,000 upon agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies
No delivery date is promised without provider approval and samples. Estimate duration after M1. New connectors, extra roles/branches, larger batch sizes or previously excluded promises require written change request with revised price/date; do not absorb them into this budget. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions
- The operator types every amount. Software does not read the photo.
- Unconfirmed rows are excluded from CSV.
- Tally format must be supplied and tested by client.

If provider access is denied, stop and obtain approval for a manual/import fallback or re-quote; do not substitute unauthorized scraping, fabricated responses, fake paid transactions or an undocumented connector.
