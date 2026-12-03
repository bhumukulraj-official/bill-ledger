# BillLedger - GST Bill Register

- Provisional development budget: **₹32,000** (bounded pilot MVP); within the ₹25,000–₹35,000 project range. Tax treatment is unconfirmed.
- Intended buyer: SMB / CA Firm. This describes a target persona, not a verified customer.
- Build concept: The operator types GST fields, optionally attaches a private reference photo, applies a vendor category rule, resolves validation/duplicate exceptions, confirms valid rows and exports a checksum-verified CSV batch.
- Client preview: seeded screens cover the pilot. No OCR/model API and no live provider account.
- This pack narrows the original promise to an affordable pilot and adds the validation/export evidence needed at this price. Original stack suggestions are not mandatory architecture decisions.

## Read in order
1. [product/PILOT_SPEC.md](docs/product/PILOT_SPEC.md) — BRD, per-feature FRD behavior and owned open decisions.
2. [product/PRD.md](docs/product/PRD.md) — Users, pilot features, journey and success evidence.
3. [product/SCOPE.md](docs/product/SCOPE.md) — Included/excluded work, provisional budget, milestones and change control.
4. [architecture/ADR.md](docs/architecture/ADR.md) and [ARCHITECTURE.md](docs/architecture/ARCHITECTURE.md) — Accepted decisions, modules, data, state flow and security.
5. [engineering/TESTING_STRATEGY.md](docs/engineering/TESTING_STRATEGY.md) — Pass/fail acceptance cases and release gate.
6. [operations/DEPLOYMENT.md](docs/operations/DEPLOYMENT.md) — Environment, integration onboarding, deployment, backups and incident response.
7. [handover/HANDOVER.md](docs/handover/HANDOVER.md) — Delivery evidence, ownership transfer and unresolved decisions.
