# Deployment, integrations and operations — BillLedger

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, storage or production URL exists yet. Runtime: one Next.js full-stack application with server-side validation/export modules and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host or managed Next.js environment, one PostgreSQL database and private photo/export storage with encryption and access control.
- Client accountant/owner supplies the CSV/Tally column specification and sample (BL-01), GSTIN/rounding/duplicate rules (BL-02 to BL-04), category list/rules (BL-05), photo limits/retention (BL-06), representative synthetic 50-bill fixture and acceptance signatory.
- No OCR, model, Tally, GST-government or other live provider account is required. The client pays hosting/storage and any future provider fees directly.

## Provider-specific readiness

There is no live outside API in this pilot. Before activation, verify the approved CSV mapping against the client sample, confirm private photo storage, and prove that validation/export failures cannot mark bills valid or exported. Any future OCR, Tally writeback or government validation needs a new ADR, integration contract and scope/price review.

## Environment separation

Use separate synthetic development, staging and production databases and storage prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator session.
- `BILL_PHOTO_STORAGE_DIR` or `BILL_PHOTO_BUCKET`, `BILL_PHOTO_MAX_BYTES` — private photo location and approved limit.
- `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `EXPORT_RETENTION_DAYS` — private CSV/checksum/report location and retention.
- `MAX_BILLS_PER_REGISTER=50`, `CSV_MAPPING_VERSION`, `VALIDATION_RULE_VERSION` — approved limits and reproducibility.
- `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — approved recovery baseline and sanitized logging.

Never commit real bills, GST identifiers, photos, database URLs or session secrets. Use synthetic bills until production retention and access are approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and create the production build with `npm run build`.
2. Provision PostgreSQL and private storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network access and storage permissions.
3. Deploy staging with `npm run start` behind HTTPS. Run the F1–F5 smoke and failure cases: invalid GSTIN, arithmetic mismatch, duplicate bill, unauthorized export and failed export. Verify the 50-bill limit and that only confirmed valid rows enter a batch.
4. Verify a CSV against the client mapping, control totals and checksum. Re-export the same batch ID and confirm identical rows/checksum without duplicates. Confirm photo access is operator-only.
5. Deploy production only after client approval. Record version, migration, mapping/validation versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client owner/accountant owns business approval of retention; the client technical contact owns database/storage backups and restore access. Proposed baseline until BL-06/BL-08 close: daily encrypted PostgreSQL and private-photo/export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Recovery point/time and acceptable data loss require written agreement. Export batches and their source bill versions must be restorable together.

## Monitoring and cost control

Observe application errors, validation failures/old exceptions, export failures, photo/storage growth, database health and backup age. Alert through one client-approved channel without bill contents, GST identifiers or secrets. No per-provider usage cost exists in the pilot; hosting/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect validation/export:** stop confirmation/export, preserve rule/mapping versions and affected batch, obtain accountant correction and re-run validation; never edit an exported batch silently.
- **Photo/data exposure:** revoke affected sessions/storage access, stop public sharing, preserve sanitized evidence and notify the client owner under the approved response process.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or perform an isolated restore with approval.
- **Storage/database outage:** keep bills unconfirmed/unexported, preserve retryable state and reconcile batch/row counts after recovery.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
