# Decision Record

> Complete one record per evaluated entity / initiative. Preserve the evidence references used at decision time.

## Record metadata

| Field | Value |
|---|---|
| Decision Record ID | `DR-YYYY-NNN` |
| Entity ID / name | |
| Entity type | Supplier / partner / intermediary / AI agent / other |
| Assessment scope | |
| Jurisdiction(s) | |
| Reviewer | |
| Review date (UTC) | |
| Review due / expiry | |
| Policy reference | Third-Party Trust & Evidence Gate v1.0 |
| Policy status at decision time | PROPOSED / RATIFIED / other versioned state |

## Gate assessment

| Gate | Status (PASS / GAP / FAIL) | Evidence reference(s) | Risk / rationale | Remediation owner | Due date |
|---|---|---|---|---|---|
| Human-first | | | | | |
| Lawful basis | | | | | |
| Transparency | | | | | |
| Data ownership | | | | | |
| Operational portability | | | | | |
| Evidence integrity / traceability | | | | | |

## Evidence register

| Evidence ID | Description | Source / URI / repository path | Owner | Captured at (UTC) | Version / hash | Verification notes |
|---|---|---|---|---|---|---|
| | | | | | | |

## Decision

- **Decision:** PRELIMINARY / ACCEPT / CONDITIONAL ACCEPT / REJECT
- **Decision rationale:**
- **Residual risk:**
- **Allowed actions (explicit and scoped):**
- **Blocked actions:**
- **Containment measures (if conditional):**
- **Remediation plan and closure criteria (if conditional):**
- **Review trigger / expiry:**

## Authority and traceability

| Field | Value |
|---|---|
| Decision authority / Governance Owner | |
| Approval mechanism | Authenticated commit / approved PR / digital signature / other approved mechanism |
| Approval reference | |
| Repository commit / PR | |
| Decision timestamp (UTC) | |
| Supersedes / superseded by | |

## Mandatory rules

1. A `PRELIMINARY` record documents an assessment in progress only. It does not authorize activation, delivery, protected-data access or commercial commitment, and cannot waive a mandatory gate.
2. `ACCEPT` requires PASS evidence for every mandatory gate.
3. `CONDITIONAL ACCEPT` requires explicit, non-blocking gaps, written remediation, containment, named ownership, expiry / review conditions and action-level authorization.
4. Any mandatory `FAIL`, or evidence that cannot be verified, blocks acceptance and requires `REJECT` or continued `PENDING` assessment.
5. Allowed actions must be explicit. A decision does not grant capabilities beyond the permissions and activation conditions enforced by the system.
6. Changes in scope, purpose, channel, jurisdiction, evidence freshness or material circumstances trigger reassessment.
7. Do not place secrets, unnecessary personal data or restricted source material in this record. Reference controlled evidence locations instead.
