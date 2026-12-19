# COGNOS∆ — Third-Party Trust & Evidence Gate

> **Policy status: PROPOSED — not ratified.**  
> This document is a governance baseline. It does not constitute legal validation or, by itself, authorize an operational action.

## Document control

| Field | Value |
|---|---|
| Artifact | Third-Party Trust & Evidence Gate |
| Version | 1.0 |
| Status | **PROPOSED** |
| Owner | COGNOS∆ Governance |
| Scope | Third-party entities, partners, intermediaries and AI agents |
| Decision model | Evidence-based |
| Review | Periodic / upon material change |
| Ratification | Not occurred — a traceable repository event is required |
| Legal validation | Pending — a separately versioned legal annex is required |
| Materialization | This file is materialized by the current change; no ratification is implied |

## 1. Purpose and scope

This policy establishes a reusable, evidence-based gate for evaluating third-party entities, partners, intermediaries, suppliers and AI agents before granting access, activating integrations, enabling data processing, authorizing delivery or making commercial or operational commitments.

The gate is designed to be applied across domains. Evidence requirements may vary by service, data category, communication channel and jurisdiction; the mandatory control areas remain consistent.

## 2. State taxonomy

| State | Applies to | Meaning |
|---|---|---|
| `PROPOSED` | Policy / artifact | Drafted, not ratified in the repository |
| `PENDING` | Entity / initiative | Awaiting evidence for mandatory gates |
| `PRELIMINARY` | Decision Record | Documents an ongoing assessment; does not authorize activation or waive a gate |
| `ACCEPT` | Formal decision | All mandatory gates passed with persistent evidence |
| `CONDITIONAL ACCEPT` | Formal decision | Only non-blocking gaps remain, with written remediation and effective containment |
| `REJECT` | Formal decision | A mandatory gate failed or evidence is not verifiable |

**State separation:** the policy state is independent of the state of an evaluated entity.

Current reference baseline for the initial use case:
- Policy: `PROPOSED`
- Meravigliä / QR stand assessment: `PENDING`
- Ratification: not occurred
- Legal validation: pending
- Repository materialization: performed through this proposed change only; no ratification implied

## 3. Constitutional principles

1. **Human-first** — technology and processes serve human dignity, autonomy and clarity.
2. **Lawful basis before access** — each processing purpose requires a legal-basis assessment specific to purpose, channel and jurisdiction.
3. **Transparency by design** — GDPR roles, purposes and data flows are documented and understandable.
4. **Data ownership** — access, export, deletion and exit conditions are explicit.
5. **Operational portability** — *Data portability must be operational, not merely contractual.* Recovery of data and configurations in usable formats must be demonstrable.
6. **Evidence before commitment** — no operational or commercial commitment is authorized by this policy without written, verifiable evidence and the required formal decision.

## 4. Gate lifecycle

### 4.1 Pre-engagement

No activation, final delivery, access to protected data or commitment that depends on this gate may proceed before mandatory requirements have been assessed. Any permitted preliminary interaction must remain within its explicitly authorized scope.

### 4.2 Evidence capture

Answers, documents, responsibilities, technical details and exit conditions must be retained in a persistent, reviewable form. Evidence references must identify the source, date, owner and relevant version where applicable.

### 4.3 Decision gate

The assessment must be recorded using the Decision Record template. A formal decision is distinct from a preliminary assessment and must be supported by evidence for every mandatory gate.

## 5. Decision matrix

| Area | Required evidence | Gate |
|---|---|---|
| Human-first | Transparent customer journey; no satisfaction-based filtering or review gating | Mandatory |
| Lawful basis | Case-specific assessment for each purpose and channel | Mandatory |
| Transparency | Documented GDPR roles; Article 28 DPA or Article 26 arrangement where applicable | Mandatory |
| Data ownership | Access, export, deletion and termination conditions | Mandatory |
| Operational portability | Effective test of recovery of data and configurations in usable formats | Mandatory |
| Evidence | Written, persistent and traceable confirmation | Mandatory |

A gate cannot be marked `PASS` solely on the basis of an unsupported verbal assurance.

## 6. Decision semantics

### ACCEPT

All mandatory gates have passed and their supporting evidence is persistently referenced.

### CONDITIONAL ACCEPT

Only minor, non-blocking gaps remain. The Decision Record must specify:
- each gap and its risk;
- a named remediation owner;
- a deadline or closure condition;
- containment measures;
- the exact actions permitted during the conditional period;
- review and expiry conditions.

A conditional decision is not a general authorization. The Policy Decision Point must verify that the requested action is explicitly permitted by the recorded conditions and containment measures.

### REJECT

A mandatory gate has failed, evidence is unverifiable, or the risk cannot be acceptably contained.

### PRELIMINARY

A `PRELIMINARY` Decision Record documents work in progress only. It cannot waive mandatory gates or authorize activation, delivery, protected-data access or commercial commitments. Promotion to a formal decision requires persistent evidence for all mandatory gates and a repository-recorded decision.

## 7. Legal validation boundary

This policy states governance principles; it is not a legal opinion and does not determine the lawful basis for any specific processing operation.

A separately versioned legal annex must document jurisdiction-specific research and review. For Austria / EU, qualified legal review should verify the current applicable text and its application to the concrete facts, including:
- Austrian Telecommunications Act 2021 (`TKG 2021`), § 174, where relevant to electronic communications;
- Austrian Unfair Competition Act (`UWG`);
- GDPR, including lawful bases, controller / processor / joint-controller roles, data-subject rights and applicable contractual arrangements.

The legal basis for a review request must not be presumed to be contract performance or legitimate interest. Each purpose and channel requires a concrete assessment. Marketing contact collection and subsequent communications require a separate assessment, including consent where required, withdrawal and the prohibition of conditioning.

Where a supplier processes personal data on behalf of a controller, an Article 28 GDPR agreement is required where applicable. Joint controllership must be assessed separately under Article 26 GDPR where applicable.

**Legal validation is a prerequisite to policy ratification, not an effect of this policy.**

## 8. Reuse clause

This model applies to suppliers, technology partners, intermediaries and AI agents. Mandatory gate areas remain stable; evidence requirements vary by domain, channel, data category and jurisdiction.

## 9. Ratification event

Ratification occurs only after all of the following are completed:

1. The policy is present in the repository at the canonical path.
2. The separately versioned legal annex is available and explicitly referenced.
3. A ratification Decision Record is completed.
4. Governance Owner approval is recorded through a verifiable mechanism:
   - authenticated Git commit with verifiable GPG / SSH signature on the governance branch; or
   - approved Pull Request with traceable review, merge commit and explicit reference to the ratification Decision Record; or
   - digital signature applied to the ratification document archived in the repository.
5. The policy status changes from `PROPOSED` to `RATIFIED` in the same traceable commit / PR event.

Until all requirements are met, the policy remains `PROPOSED`. No statement in a conversation constitutes ratification.

## 10. Architectural rule

No agent declaration can replace persistent and verifiable evidence in the governance system.

## 11. Reference principle

> Trust is not assumed. It is established through verifiable evidence, explicit responsibilities and controlled commitments.

**COGNOS∆ does not trust blindly and does not distrust in advance. It verifies, documents and decides.**

---

## Change control

This file is a proposed governance artifact. Its presence in the repository records materialization only. It does not imply approval, legal validation, operational activation or ratification.
