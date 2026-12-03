# Architecture Decision Records — BillLedger

These records cover the ₹32,000 bounded pilot for one SMB/CA-firm operator and up to 50 bills.

## ADR-001 — Next.js full-stack application with server-side domain modules

- **Status:** Accepted
- **Context:** The pilot needs an operator screen for entry, exception correction, confirmation and export history. It does not need a separate public frontend, mobile app or multiple deployable backends.
- **Decision:** Use one maintained Next.js full-stack application. Keep bill validation, vendor-rule matching, confirmation and export in server-side domain modules. Use server-side validation for every mutation; do not trust browser-calculated totals or statuses.
- **Consequences:** One deployment and one codebase keep the pilot bounded. The client must approve the hosting runtime and database. Any future OCR/model extraction, Tally connector or multi-client CA tenancy requires a new ADR and scope/price review.

## ADR-002 — PostgreSQL system of record and private photo references

- **Status:** Accepted
- **Context:** Bills, validation issues, confirmations and export batches need relational integrity and an audit trail. Photos are reference evidence and may contain sensitive data.
- **Decision:** Use PostgreSQL for `Bill`, `VendorRule`, `ValidationIssue`, `ExportBatch` and `AuditEntry`. Store money as integer paise and timestamps in UTC. Store photos in private object storage or a private database-backed store with a key, type/size metadata and authorized access only; never expose a public source URL. Use foreign keys and business/owner scope on every query.
- **Consequences:** Control totals and export history are reproducible. The client must provide private storage, retention and backup decisions. Exact indexes, photo retention and the 50-bill limit are enforced server-side. A future OCR pipeline needs a separate data-processing and provider decision.

## ADR-003 — Single-operator authorization and audited overrides

- **Status:** Accepted
- **Context:** The pilot has one operator and no public respondent. The important permission boundaries are operator versus worker and one business versus another, not a large role hierarchy.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and server-side authorization. Every bill/rule/export query checks business scope. The worker may validate and render exports but may not confirm bills or resolve issues. Duplicate overrides and edits after confirmation require an operator reason and an audit entry.
- **Consequences:** No public signup or complex RBAC is built. The client must name the operator and acceptance owner. If a CA firm needs multiple staff or client businesses, a new tenancy/role ADR and price are required.

## ADR-004 — Deterministic validation and synchronous export for 50 rows

- **Status:** Accepted
- **Context:** The added value at ₹32,000 is reliable exception handling and a verifiable export, not an AI pipeline. Fifty rows do not justify a queue or a separate worker service.
- **Decision:** Run validation synchronously on save and on operator-requested revalidation. Use deterministic, versioned rules for GSTIN format, required fields, arithmetic/rounding and duplicate candidates. Render CSV synchronously for the approved 50-row limit, persist the batch and checksum, and make retries idempotent by batch ID. Record the validation-rule version and CSV mapping version on every result.
- **Consequences:** Behavior is testable without a model or queue. Large registers, OCR, background imports and direct Tally writeback are later-phase work. A validation or mapping change must be versioned so an old export can be explained and reproduced.
