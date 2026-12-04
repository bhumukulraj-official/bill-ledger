# PROGRESS — BillLedger

Build agents update this file at the end of every stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Case status: `NOT RUN`, `PASS`, `FAIL`. Never mark `PASS` without a recorded run.

## Prompts

| Prompt | Stage | Status | Commit / PR | Notes |
|---|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | | |
| 11-plan | Start | NOT STARTED | | |
| 12-scaffold | Start | NOT STARTED | | |
| 13-ci-guardrails | Start | NOT STARTED | | |
| 14-data-model | Start | NOT STARTED | | |
| 15-auth-permissions | Start | NOT STARTED | | |
| 16-cross-cutting-foundations | Start | NOT STARTED | | |
| 20-feature-F1 | Build | NOT STARTED | | |
| 21-feature-F2 | Build | NOT STARTED | | |
| 22-feature-F3 | Build | NOT STARTED | | |
| 23-feature-F4 | Build | NOT STARTED | | |
| 24-feature-F5 | Build | NOT STARTED | | |
| 33-files-and-storage | Build | NOT STARTED | | |
| 38-ui-states-and-a11y | Build | NOT STARTED | | |
| 39-privacy-consent-retention | Build | NOT STARTED | | |
| 50-unit-test-gap-pass | Test | NOT STARTED | | |
| 51-integration-tests | Test | NOT STARTED | | |
| 52-e2e-acceptance | Test | NOT STARTED | | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | | |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | | |
| 55-test-evidence-register | Test | NOT STARTED | | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | | |
| 57-performance-smoke | Test | NOT STARTED | | |
| 60-self-review-and-human-pass | Review | NOT STARTED | | |
| 61-security-review | Review | NOT STARTED | | |
| 62-independent-review | Review | NOT STARTED | | |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | | |
| 70-deployment-staging | Ship | NOT STARTED | | |
| 71-backup-restore-runbook | Ship | NOT STARTED | | |
| 72-handover-docs | Ship | NOT STARTED | | |
| 73-release-gate-audit | Ship | NOT STARTED | | |

Utilities `90`–`93` are run on demand and are not tracked here.

Skipped by design: `30-integration-*`, `32-payments`, `34-llm-features`, `35-background-work`, `36-realtime-or-live-updates` (reasons in `00-PLAYBOOK.md` §8).

## Acceptance cases

| Case | Owning prompts | Lowest level (e2e journey) | Status |
|---|---|---|---|
| BL-F1-P | 20, 33 | unit + integration (J1) | NOT RUN |
| BL-F1-F | 20, 33, 15 | unit + integration | NOT RUN |
| BL-F2-P | 21 | unit + integration | NOT RUN |
| BL-F2-F | 21, 15 | unit + integration | NOT RUN |
| BL-F3-P | 22 | unit + integration (J2) | NOT RUN |
| BL-F3-F | 22, 23 | integration | NOT RUN |
| BL-F4-P | 23 | integration (J1) | NOT RUN |
| BL-F4-F | 23, 54 | integration | NOT RUN |
| BL-F5-P | 24 | integration (J1) | NOT RUN |
| BL-F5-F | 24, 15 | integration (J3) | NOT RUN |
| BL-ST-01 | 20, 22, 23, 24, 50 | unit (property-based) | NOT RUN |
| BL-ST-02 | 20, 22, 24 | unit + integration | NOT RUN |
| BL-ST-03 | 24, 54 | integration | NOT RUN |
| BL-ST-04 | 24 | unit + integration | NOT RUN |
| BL-ST-05 | 24, 54 | integration | NOT RUN |
| BL-SEC-01 | 15, 53 | integration | NOT RUN |
| BL-SEC-02 | 33, 53 | integration | NOT RUN |
| BL-SEC-03 | 20, 33, 53 | unit + integration | NOT RUN |
| BL-OPS-01 | 70, 71, 55 | manual evidence | NOT RUN |
| BL-GATE-01 | 55, 61, 62, 73 | review evidence | NOT RUN |

## Delivery gates

| Gate | Status | Evidence |
|---|---|---|
| M1 scope feasibility | PENDING | |
| M2 reviewable pilot | PENDING | |
| M3 handover | PENDING | |

## Decisions and deviations

(none yet)
