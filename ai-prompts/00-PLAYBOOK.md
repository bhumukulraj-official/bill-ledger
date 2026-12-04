# 00 — Playbook · BillLedger (human guide)

Everything an agent needs is inside this repo (`docs/`, `internal-files/`, `ai-prompts/`). This suite is self-contained and can be handed to any coding agent with file access and a shell.

## 1. Product, stack, gates

- **BillLedger — GST Bill Register.** One operator (SMB owner/accountant or CA-firm staff) types GST fields for up to 50 bills, optionally attaches a private reference photo, applies an ordered vendor-category rule, resolves validation/duplicate exceptions, confirms valid rows and exports a checksum-verified CSV batch. Provisional budget ₹32,000 (tax unconfirmed). Proposed pilot, not built (`README.md`, `docs/product/SCOPE.md`).
- **Stack (ADR-001/002):** one Next.js full-stack app with server-side domain modules, PostgreSQL, private photo/export storage. ORM, auth library, host and storage backend are `OPEN` (`docs/operations/DEPLOYMENT.md` only *proposes* npm, Prisma, `npm run start`).
- **Gates (`docs/product/SCOPE.md`):** M1 scope feasibility (CSV mapping, validation/rounding/duplicate policy, categories/rules, photo limits, fixtures confirmed) · M2 reviewable pilot on staging (F1–F5 plus invalid GSTIN, arithmetic mismatch, duplicate, permission failure, failed export evidence) · M3 handover (acceptance tests, repo/export, deploy instructions, backup/restore evidence, checksum verification, named signatory acceptance).

## 2. Run order

Run numerically, with one exception: **`16` runs before any `20+` feature prompt** (it is numerically earlier, so the order is simply 10 → 16, then 20 →). One stage per chat for long stages. Commit after each green stage. `Fresh chat` = start a new chat with no earlier history.

| # | Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint question for you |
|---|---|---|---|---|---|---|
| 10 | discovery-spec-lock | Plan (read-only) | yes | all docs, 01, 02 | `_state/SPEC-LOCK.md` | Did the owner answer the 7 questions and approve or reject each ASSUMPTION? |
| 11 | plan | Plan then Agent | yes | docs, SPEC-LOCK | `_state/PLAN.md` | Approve PLAN.md before running 12? |
| 12 | scaffold | Agent | yes | 01, 02, PLAN | tooling, README, first commit | Are the pinned versions and commands acceptable? Copy 01 into the repo as `AGENTS.md` |
| 13 | ci-guardrails | Agent | yes | 02 §S2, S8 | CI, CODEOWNERS, PR template | Have you set branch protection and reviewers (human-only)? |
| 14 | data-model | Agent | no | ARCHITECTURE, ADR, SPEC-LOCK | schema, migrations, seed | Do the constraints match SPEC-LOCK (GAP-02/03/08)? |
| 15 | auth-permissions | Agent | no | ADR-003 | operator auth, denial tests | Is the operator account provisioning acceptable (GAP-06)? |
| 16 | cross-cutting-foundations | Agent | no | 02 §S5, S6 | logger, env, error envelope, helpers | Review the shared helpers; features will rely on them |
| 20 | feature-F1 (enter bills) | Plan then Agent | no | PILOT_SPEC §F1 | golden example | Is this the code style you want copied by F2–F5? |
| 21–24 | feature-F2 … F5 | Plan then Agent | no | matching spec section, F1 files | features | Per-slice diff review |
| 33 | files-and-storage | Agent | no | ADR-002 | private photo upload/access | Is BL-06 closed? |
| 38 | ui-states-and-a11y | Agent | no | 02 §S4 | state/a11y pass | Walk the screens on a phone |
| 39 | privacy-consent-retention | Agent | no | 02 §S3 | data inventory, retention script | Does counsel/owner approve retention? |
| 50–52 | unit gap / integration / e2e | Agent | no | TESTING_STRATEGY | tests | Read every new test name |
| 53 | negative-security-privacy-tests | Agent | **yes** | docs only, not the code | denial/security tests | Human review every assertion |
| 54–57 | concurrency / evidence / a11y / perf | Agent | no | | tests, evidence | Is anything still `NOT RUN`? |
| 60 | self-review | Agent | no | diff | cleaned diff | |
| 61 | security-review | Plan (read-only) then Agent | no | ADR-003, 02 §S1 | findings, fixes | Accept or defer each finding |
| 62 | independent-review | Read-only | **yes** | docs, repo | findings only | Triage findings |
| 63 | supply-chain-and-license-audit | Agent | no | lockfile | audit report | Any licence blocking handover? |
| 70–73 | staging / backup-restore / handover / release gate | Agent | no | DEPLOYMENT, HANDOVER | staging evidence, docs, gate report | You (not the agent) mark gates and acceptance |
| 90–93 | bugfix / change request / resume / dependency update | per file | per file | | | Use as needed |

Use Plan Mode for `10`, `11`, `91` and the review prompts (`61`, `62`).

## 3. Traceability (acceptance case → prompts → level)

IDs `BL-Fn-P/F` come from `docs/engineering/TESTING_STRATEGY.md`. The unnumbered checks in that file get suite-assigned IDs: `BL-ST-01…05` (state, calculation, retry), `BL-SEC-01…03`, `BL-OPS-01`, `BL-GATE-01` (release gate). 20 cases in total.

| Case | Meaning (short) | Owning prompts | Lowest level (e2e journey) |
|---|---|---|---|
| BL-F1-P | bill saves in `entered`, photo private/linked, paise round-trip | 20, 33 | unit + integration (J1) |
| BL-F1-F | invalid input/photo/cross-business rejected, no confirmable bill | 20, 33, 15 | unit + integration |
| BL-F2-P | ordered rule proposes category + rule ID; no match = uncategorized | 21 | unit + integration |
| BL-F2-F | empty match text/unapproved category blocked; deterministic conflicts; non-operator denied | 21, 15 | unit + integration |
| BL-F3-P | clean → `validated`; mismatch/GSTIN/duplicate → `needs_correction`; correction clears | 22 | unit + integration (J2) |
| BL-F3-F | service failure ≠ valid; override needs reason; worker cannot resolve; edit confirmed → revalidate | 22, 23 | integration |
| BL-F4-P | operator confirms valid bill, actor/timestamp recorded | 23 | integration (J1) |
| BL-F4-F | open issue/stale version/concurrent edit/worker/anonymous cannot confirm | 23, 54 | integration |
| BL-F5-P | CSV + batch with count, totals, checksum; same batch ID, no duplicates | 24 | integration (J1) |
| BL-F5-F | no confirmed rows = empty state; failure leaves retryable batch; cross-business denied | 24, 15 | integration (J3) |
| BL-ST-01 | every legal and illegal transition | 20 (table), 22, 23, 24, 50 | unit (property-based) |
| BL-ST-02 | rounding boundary, zero, credit/negative if approved, 100x paise check | 20, 22, 24 | unit + integration |
| BL-ST-03 | same export twice; crash after persist before download | 24, 54 | integration |
| BL-ST-04 | control totals equal included rows; excluded rows counted | 24 | unit + integration |
| BL-ST-05 | mapping/rule version change never rewrites an old export | 24, 54 | integration |
| BL-SEC-01 | anonymous and cross-business denial on bills, rules, photos, exports | 15, 53 | integration |
| BL-SEC-02 | photos private/type-size checked/absent from URLs and logs; exports clean | 33, 53 | integration |
| BL-SEC-03 | input limits: long vendor, bad GSTIN, HTML/script, oversize photo, bad date | 20, 33, 53 | unit + integration |
| BL-OPS-01 | staging, restore drill, representative bill/export verified | 70, 71, 55 | manual evidence |
| BL-GATE-01 | no critical/high defect open; evidence register complete | 55, 61, 62, 73 | review evidence |

E2E journeys (`52`): **J1** happy path enter → validate → confirm → export (BL-F1-P, BL-F3-P, BL-F4-P, BL-F5-P). **J2** exception → correct → revalidate (BL-F3-P). **J3** failed export → retry same batch ID (BL-F5-F). Everything else stays at unit/integration.

## 4. Open-decision register

`10` runs first. The owner must answer before gated prompts run. `BL-xx` IDs are from `docs/product/PILOT_SPEC.md` §3. `GAP-xx` IDs are gaps found in the docs and defined in §9; they are gates in this suite.

| ID | Decision | Owner | Blocks prompts |
|---|---|---|---|
| BL-01 | CSV/Tally columns, encoding, date format, sample | Client accountant | 24, 51, 52, 53, 70 (M1) |
| BL-02 | GSTIN requirement by vendor type, format checks | Client accountant | 22, 50 |
| BL-03 | Rounding tolerance, credit-note/negative handling | Client accountant | 14, 20, 22, 24, 50 |
| BL-04 | Duplicate rule, normalised fields, override owner | Client owner + accountant | 22, 23, 33, 53 |
| BL-05 | Category list, rule priority, match types, initial rules | Client accountant | 14, 20, 21, 22, 50 |
| BL-06 | Photo types/size, retention, storage location | Client owner | 14, 33, 39, 53, 70, 71 |
| BL-07 | Validation workflow + export batch included | Resolved | none |
| BL-08 | Named acceptance signatory, 50-bill fixture | Client owner | 51, 52, 55, 70, 71, 73 (M2/M3) |
| BL-09 | Tax, revisions, warranty/support, IP | Studio lead + Client owner | contract only; 73 reports it |
| GAP-01…GAP-11 | see §9 | Studio lead + Client owner | per §9 |

## 5. Human-only tasks

Client accountant: CSV/Tally spec, GSTIN/rounding/duplicate/category policy, sample bills. Client owner: photo policy, retention, acceptance signatory, 50-bill fixture. Client technical contact: hosting, PostgreSQL, private storage, backups, restore access, billing. Studio lead: quote, tax treatment, IP/warranty terms, repository access. Also human-only: production credentials, DNS/HTTPS certificates, branch protection and reviewer assignment, legal review, client sign-off (M1–M3), payment receipt confirmation (never from a screenshot), production deploy approval, use of any real bill data.

## 6. Operating the agent safely

- Use a sandbox or dev container. Do not auto-accept destructive commands. No `curl | sh`, no force-push, no dropping any database that is not a disposable test database.
- No production credentials or real bills, GSTINs or photos in any session. Synthetic data only.
- Keep `.env*` and keys out of agent context (`.cursorignore`, created by `12`).
- Read every file in each diff before committing. Record the tool and model in the PR description.
- Review the `AGENTS.md` copy of `01-AGENT-RULES.md` as a protected file.

## 7. Working rules

One stage per chat for long stages; commit after each green stage; run `53` and `62` in fresh chats; if the agent drifts, revert and refine the prompt instead of patching with follow-ups. Update `_state/PROGRESS.md` after each stage.

## 8. Skipped prompts

| Prompt | Reason |
|---|---|
| `30-integration-*` | No integration contract files exist; `docs/operations/DEPLOYMENT.md` states there is no live outside API. |
| `32-payments` | `PAYMENTS = NO`; the app takes no payments. |
| `34-llm-features` | `LLM = NO`; no OCR/model API (`docs/product/SCOPE.md`). |
| `35-background-work` | No worker process or queue: ADR-004 makes validation and export synchronous. The "worker/service" role is an in-process actor (GAP-09). Retention clean-up is a one-off script in `39`. |
| `36-realtime-or-live-updates` | `REALTIME = NO`. |

## 9. Doc gaps and standards conflicts

- **GAP-01** ORM, auth mechanism, host, storage backend are only "proposed" or "client approves" (`DEPLOYMENT.md`, ADR-001/002). Gate for `12`, `14`, `15`, `70`.
- **GAP-02** Edit-after-confirm "creates a new version" and "export rows stay immutable", but no entity stores earlier bill versions (`Bill` has one `version` field; `ExportRow` points at `billVersion`). Needs a bill-version snapshot. Gate for `14`, `23`, `24`.
- **GAP-03** Retry "uses a new attempt under the same batch ID" but there is no attempt record; batch status values other than `failed` and the origin of the batch ID (client idempotency key or server) are undefined. Gate for `14`, `24`, `54`.
- **GAP-04** The 50-bill limit is undefined as a cap (per business, per period, lifetime) and no delete/void feature is documented. Do not build delete. Gate for `14`, `20`, `54`.
- **GAP-05** "Date not in an unapproved future period" has no period policy. Gate for `20`, `22`.
- **GAP-06** Operator provisioning, password reset, lockout and MFA are not described. Gate for `15`.
- **GAP-07** Standards addition: CSV formula-injection neutralisation for text cells may conflict with mapping fidelity. Gate for `24`.
- **GAP-08** `Bill` lacks the matched rule ID (F2 output), photo type/size/hash metadata (ADR-002, duplicate signal) and timestamps in the listed fields; ADR-002 omits `ExportRow`. Gate for `14`.
- **GAP-09** "Worker/service" is a permission role, but ADR-004 says no separate worker. It is implemented as an in-process service actor recorded in `AuditEntry`. Gate for `15`.
- **GAP-10** Retention and erasure: exports are meant to stay immutable evidence while photos/data may need deletion; no rule reconciles them (`EXPORT_RETENTION_DAYS`, BL-06). Gate for `33`, `39`.
- **GAP-11** F1 says a saved bill is `entered`, while ADR-004 says validation runs synchronously on save, and no doc says what editing a `validated` bill does. Assumption: the create service writes `entered`, the save use case then calls categorization and validation; editing a `validated` bill returns it to `entered`. Gate for `20`, `22`, `23`.
- **Docs vs standards:** `02-STANDARDS.md §S3` notice/consent screens are not built because there are no public or data-subject-facing users (`PILOT_SPEC.md` §2 roles); only data inventory, retention, erasure and breach readiness are built. `02-STANDARDS.md §S1` login rate limits and `§S12` targets are baseline additions the docs do not mention; `PRD.md` says no SLAs are sold, so §S12 figures are verification targets, not commitments. Single business scope vs mandatory cross-business denial tests: the schema carries `businessId`, tests use two synthetic businesses, and no multi-business UI is built (multi-client CA tenancy is excluded).
- `PILOT_SPEC.md` names a rule "match type" but never lists the types, and does not say whether a category proposal may replace an operator-entered category (BL-05 must define both; default: exact and contains, case-insensitive, proposal fills only an empty category). `HANDOVER.md` says to retain evidence in `TESTING_STRATEGY.md`, while the suite writes `docs/engineering/TEST_EVIDENCE.md`; the human decides whether to link them.
- `TESTING_STRATEGY.md` mentions the "approved CSV mapping" but no mapping file format; `PILOT_SPEC.md` says the client supplies it. `TESTING_STRATEGY.md` unnumbered checks have suite-assigned IDs (§3).

## 10. For the client's counsel or compliance reviewer

Treatment of GSTINs, vendor names and bill photos under India's DPDP Act 2023 and Rules 2025 (core obligations reported to start 13 May 2027; confirm dates and applicability) · retention and erasure periods for photos, bills and exports · whether sole-proprietor vendor names count as personal data · security-log retention · breach-notification procedure · whether validation/duplicate output may be described to end users at all (it is a review aid, not tax advice) · tax treatment of the fee, IP and warranty terms (BL-09). The suite builds technical measures only and claims no compliance.
