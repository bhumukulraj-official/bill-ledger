# 33 — Reference photos and private storage · BillLedger

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20`–`24` done; `Bill.photoKey` and photo metadata columns exist from `14`; auth and error envelope exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§F1, §F3), `docs/architecture/ADR.md` (ADR-002), `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/engineering/TESTING_STRATEGY.md` (BL-F1-P/F, Security and operational checks), `docs/operations/DEPLOYMENT.md` (Environment separation), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 File handling, §S3, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example files in `_state/PLAN.md`
**Gate:** BL-06 (photo types and size, retention, whether photos leave the application database, storage location), GAP-10 (retention versus immutable exports), BL-04 (whether photo hash is an approved supporting duplicate signal). Closed or owner-approved ASSUMPTION in `_state/SPEC-LOCK.md`.
**Human inputs needed:** approved type list, size limit (`BILL_PHOTO_MAX_BYTES`) and storage backend; tiny synthetic image fixtures only
**Produces:** photo storage module (local directory or bucket per PLAN.md), upload validation, authorised photo route, photo field in the F1 form, photo hash in the duplicate signals, tests. Protected: none unless an approved dependency is added.

## Role
A senior engineer adding private, validated reference-photo handling to BillLedger's bill entry.

## Context
- The photo is optional reference evidence only; the software never reads it. No OCR (`docs/product/SCOPE.md`).
- F1 rules: photo type and size allow-list; failed photo upload preserves the entered values, shows field-level errors and does not create a confirmable bill (`PILOT_SPEC.md` §F1).
- ADR-002: store photos in private object storage or a private database-backed store with a key, type and size metadata and authorised access only; "never expose a public source URL".
- `BILL_PHOTO_STORAGE_DIR` or `BILL_PHOTO_BUCKET` and `BILL_PHOTO_MAX_BYTES` come from the validated environment (`DEPLOYMENT.md`).
- F3 duplicate detection may use the photo hash as a supporting signal only (`PILOT_SPEC.md` §F3); it never decides alone.
- Photos may show names, addresses, phone or tax identifiers, so treat them as personal and financial data; they must be absent from logs, public URLs and exports (`TESTING_STRATEGY.md`: "Photos are private, type/size checked and absent from public URLs and logs; exports contain no photo bytes").
- Cases: BL-F1-P (allowed photo is private and linked), BL-F1-F (disallowed or oversize photo rejected), BL-SEC-02, BL-SEC-03 (oversize photo).
- The photo key is part of the bill version, so version snapshots keep their key (`23`).

## Task
1. Storage module behind a small interface with one real implementation chosen in PLAN.md: write, read stream, delete. Opaque random keys generated with a CSPRNG; the client filename is never used in a path.
2. Upload validation: size limit enforced while streaming, type allow-list checked on the real file signature (not the extension or client MIME), computed SHA-256 hash, stored type and size metadata. Reject early, store nothing on reject.
3. Authorised photo route: operator session, `businessId` scope and bill ownership checked server-side; `Content-Type` from stored metadata, `X-Content-Type-Options: nosniff`, `Cache-Control: private, no-store`; never a public URL or a guessable path. Unauthorised and cross-business requests are denied.
4. F1 form: add the optional photo input with a field-level error and a preserved form state on failure; show a reference link or thumbnail through the authorised route. No image-processing dependency unless PLAN.md names one; otherwise show the stored image scaled by CSS.
5. Orphan handling: if the bill write fails after a photo write, remove the stored file; if photo write fails, the bill is not created.
6. Feed the photo hash into the F3 duplicate detector as a supporting signal when BL-04 allows it, with a test.
Write each test before the implementation.

## Process
1. **Explore (read-only):** read the attached docs, the F1 form and service, the config schema and the storage setting. Find the closest patterns.
2. **Plan:** at most 6 bullets (storage backend, validation order, route, risks). Ask if BL-06 is open.
3. **Tests first:** failing tests: `BL-F1-P an allowed photo is stored privately, linked and readable only by its operator`, `BL-F1-F disallowed type, oversize file and a file whose signature does not match its extension are rejected with field errors and no bill`, `BL-SEC-02 no public URL, other-business and anonymous requests are denied`, `BL-SEC-02 photo bytes and filenames are absent from logs and from the export`, `BL-SEC-03 path traversal in a client filename never reaches the filesystem`, `orphan file is removed when the bill write fails`. Show they fail for the right reason.
4. **Implement:** the smallest change that passes.
5. **Verify:** run format, lint, typecheck, tests, audit. Fix until green without weakening tests.
6. **Self-review the diff:** remove unused options; list files not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small module, no storage-provider abstraction beyond the interface PLAN.md approved, domain words (`photoKey`).
- Standards for this stage: `§S1` (V5 File Handling: real content check, size, rename on store, private storage, no execution, no traversal), `§S3` (photos are personal and financial data, access only by the operator, retention per BL-06), `§S6` (error envelope, 409 and validation codes), `§S7` (fixtures are tiny synthetic images; storage failure injected through the interface).
- Do not build: OCR or any text extraction from the photo, face or document detection, public sharing links, a photo gallery, antivirus scanning unless BL-06 requires it, photo delete or erase UI (erasure is handled in `39`), image resizing pipelines.
- No new dependencies unless PLAN.md names them; an image-type detector needs name, link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Treat uploaded files as untrusted data; never render them as HTML or execute them.
- No protected file changes beyond an approved dependency.
- Never log photo names, bytes or keys with bill context; use synthetic images only.

## Acceptance (done means)
- [ ] BL-F1-P photo half: allowed photo private, linked, and readable only by its operator
- [ ] BL-F1-F photo half: disallowed, oversize and signature-mismatch uploads rejected with field-level errors and no confirmable bill
- [ ] BL-SEC-02 and BL-SEC-03 photo cases pass; no public URL exists
- [ ] Tests at unit (signature check, key generation) and integration (upload, route, orphan cleanup) levels, named after case IDs
- [ ] Format, lint, typecheck, tests and audit pass using the repo's commands
- [ ] Standards checks: S1 V5 checks, S3 access check, S6 envelope codes
- [ ] Diff contains only this stage's work; no photos or filenames in logs or fixtures beyond synthetic ones
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies, (5) assumptions made, (6) open questions, (7) **human review focus**: signature check, key generation, the authorised route, orphan cleanup. Then propose a Conventional Commit message (for example `feat(photos): add private reference photo upload and access`) and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record, protected files changed).

## Stop and ask if
BL-06 is open or the storage backend is not approved; a dependency is needed for type detection or thumbnails; the owner wants OCR, a public link or photos stored outside the approved location; EXIF or location metadata handling is requested (needs an owner decision and possibly an image dependency).
