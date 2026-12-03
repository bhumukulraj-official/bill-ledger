# Architecture — BillLedger

Status: proposed minimal design for the ₹32,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules.** Modules: operator identity/configuration → bill entry/private photo → vendor rules → deterministic validation/exception queue → operator confirmation → CSV export batch → audit/error handling. Every mutation passes server-side validation and business-scope authorization before a database write.

Data flow: entered bill → category proposal → versioned validation → operator correction/confirmation → confirmed batch selection → CSV/checksum persistence. Validation and export are synchronous at the approved 50-row limit. A failed export leaves confirmed bills unchanged and the batch retryable.

## Conceptual data model and access

- `Bill(id,businessId,vendor,billDate,gstin,taxablePaise,gstPaise,totalPaise,photoKey,category,status,version,confirmedBy,confirmedAt)` — Operator read/write; worker read/validate. Money is integer paise.
- `VendorRule(id,businessId,matchText,matchType,category,priority,enabled)` — Operator read/write; worker read. Unique approved priority per business.
- `ValidationIssue(id,billId,code,field,severity,message,status,resolvedBy,resolutionReason,ruleVersion)` — Operator read/resolve; worker create. Open blocking issues prevent confirmation.
- `ExportBatch(id,businessId,mappingVersion,status,rowCount,taxableTotalPaise,gstTotalPaise,grandTotalPaise,checksum,createdBy,createdAt)` — Operator read/create; worker render/update. Batch ID is idempotent.
- `ExportRow(batchId,billId,billVersion,rowNumber)` — Operator read; worker create. Unique batch + bill + version prevents duplicate rows.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact photo bytes and sensitive values.

All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys prevent cross-business or orphaned export rows. Photos are private and referenced by key. Exact indexes, retention and the 50-bill constraint are implemented after BL-01 to BL-06 close.

## State flow and invariants

`entered → categorized → validated → confirmed → exported`

- Save with an active matching rule: `entered → categorized`; no match can still proceed to validation as uncategorized.
- Successful validation: `entered|categorized → validated`; blocking issue: `entered|categorized → needs_correction`.
- Operator correction: `needs_correction → entered|categorized`; revalidation is required.
- Operator confirmation: `validated → confirmed`; worker cannot confirm.
- Successful export: `confirmed → exported`; failed export leaves the bill `confirmed` and the batch `failed`.
- Editing a confirmed/exported bill creates a new version and returns it to `entered`; earlier export rows remain immutable.

Reject stale-version mutations and actions that do not apply to the current state. A validation-service failure never becomes valid. A retry uses the same batch ID and cannot duplicate rows.

## Security and privacy model

- Single-business scope. Every bill, rule, issue, photo and export query checks business ownership; there are no public routes.
- One maintained operator authentication mechanism with secure sessions/CSRF protection as applicable. Worker permissions are limited to validation/export and cannot confirm or override.
- Store secrets server-side; photos are private and authorized. Validate file type/size, money/date/identifier fields and text; parameterize database access.
- Store money as integer paise and use the client-approved rounding policy. Record validation-rule and CSV-mapping versions so results can be reproduced.
- Use synthetic bills until the client approves production data, retention and backup. No OCR/model provider is called in the pilot.

## Product-specific safety / design decisions

- The operator types every amount; the software does not read the photo.
- Validation and duplicate checks are review aids, not government/tax/legal validation.
- Unconfirmed or exception rows cannot be exported. Export control totals must equal included rows.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
