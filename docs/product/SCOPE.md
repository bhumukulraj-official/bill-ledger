# Scope and commercial plan — BillLedger

**Proposed bounded pilot, pending client acceptance.** Price: **₹32,000**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** Enter up to 50 bills with the approved GST fields and an optional private reference photo.
2. **F2:** Apply an operator-saved, ordered vendor-category rule; no match stays uncategorized.
3. **F3:** Validate required fields, GSTIN format, tax arithmetic/rounding and likely duplicates; provide an exception queue, correction and revalidation.
4. **F4:** Require operator confirmation for valid rows and return edited confirmed rows for revalidation.
5. **F5:** Export confirmed rows to the approved CSV with batch ID, mapping version, row count, control totals, checksum and idempotent re-export.

One business, one operator, one 50-bill register, one approved CSV mapping and one production environment. The operator types all amounts; the photo is reference only.

## Explicitly excluded / later phase

OCR, model extraction, government GST validation, direct Tally writeback, unlimited bills, tax filing and multi-client CA tenancy. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹6,400 |
| Implement the approved pilot workflow | ₹17,600 |
| Acceptance tests and defect corrections | ₹4,800 |
| Deployment instructions and handover | ₹3,200 |
| **Total** | **₹32,000** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | CSV mapping, validation/rounding/duplicate policy, categories/rules, photo limits and representative fixtures confirmed | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F5 demonstrated on staging with invalid GSTIN, arithmetic mismatch, duplicate, permission failure and failed export evidence | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and batch checksum verification | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹16,000 on accepted quote/agreement; 50% ₹16,000 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms the mapping, policies and samples. Estimate duration after M1. OCR, new export formats, extra registers/roles, larger bill limits, direct accounting connectors or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- The operator types every amount; the software does not read the photo. Unconfirmed or exception rows are excluded from CSV.
- The client must supply and test the CSV/Tally mapping before M2. Validation and duplicate checks are review aids, not tax/legal advice.
- If the mapping or policy is not supplied, stop and resolve M1 rather than inventing GST, rounding or export behavior.
