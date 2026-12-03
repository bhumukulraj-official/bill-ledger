# Product requirements — BillLedger

Status: approved for build. Budget envelope: ₹32,000.

## Business problem
Bill photos sit in a chat thread, so GST fields are retyped late and with mistakes. The original business claims are supplied assumptions, not independently validated market statistics.

## Users and intended result
- **Business owner/operator:** SMB / CA Firm; approves settings, outputs and exceptions.
- **End user/data subject:** the customer, member, applicant, signer or other affected person where the workflow requires one. Exact permissions and consent are confirmed at kickoff; no public signup by default.

## Pilot functional requirements
1. **F1:** Enter up to 50 bills: vendor, date, GSTIN, taxable value, GST, and total. A photo may be attached for reference.
2. **F2:** Apply a category when the vendor name matches a rule the operator saved.
3. **F3:** Require the operator to confirm the row before export.
4. **F4:** Export confirmed rows to CSV.

## Main user journey
The operator opens the seeded preview, completes one case on screen, checks the result, and confirms it in history. A failed save or export stays visible for retry. The preview calls no language, speech, vision, or image model.

Domain lifecycle proposal: `entered → categorized → confirmed → exported`.

## Acceptance and success evidence
- Demonstrate F1–F4 using client-approved synthetic fixtures and retain sanitized evidence in the handover checklist.
- Validate one normal case, one invalid input, one permission failure and one provider failure before go-live. See TESTING_STRATEGY.md for feature-specific checks.
- No unsupported claims of accuracy, legal/tax compliance, saved costs, revenue uplift or production performance. Agree numeric targets using a real representative pilot dataset before acceptance.
- For asynchronous actions, show queued/failed/retry state rather than an incorrect success message. No silent data loss or duplicate external action on a retried input.

## Dependencies and launch constraints
- The operator types every amount. Software does not read the photo.
- Unconfirmed rows are excluded from CSV.
- Tally format must be supplied and tested by client.

## Non-functional baseline
Use HTTPS, server-side secrets, least-privileged operator access, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable primary screens where a web UI is included. Baseline workload is one business and the explicit limits above, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build
Confirm actual client, user roles, permission matrix, sample inputs, provider eligibility, allowed data processing region, consent/retention policy, expected volume and acceptance signatory. Confirm whether original claims deferred by SCOPE.md need a separately priced phase.
