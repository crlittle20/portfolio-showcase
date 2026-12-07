# Factory Core Contract — Review / Governance

- Contract: ReviewRecord
- Version: 0.2.0
- Status: Approved
- Owner: Product Owner

## Purpose and consumers
Record independent reviews, original findings, reconciliation and direct human gate decisions. Consumers are the architect, independent reviewer and Product Owner. [Common conventions](../COMMON_CONVENTIONS.md) apply, including contract_version, metadata, IDs, references, timestamps and safety. [Review Protocol](../../governance/REVIEW_PROTOCOL.md) defines severity and decision authority; [Mapping template](../MAPPING_TEMPLATE.md) records project mappings.

## Required review fields
| Field | Type / format | Meaning |
|---|---|---|
| review_id | string | Stable project-scoped logical review ID |
| revision | integer >= 1 | Unique snapshot key is project_id + review_id + revision |
| gate_id | string | Stable milestone/gate ID across related reviews |
| project_id | slug | Project reviewed |
| review_type | enum | architecture, implementation, security, release, retrospective |
| reviewed_version | string | Project/milestone reviewed |
| reviewed_ref | full commit SHA | Exact source revision reviewed; mutable refs are invalid |
| reviewer | string | Safe independent reviewer identity |
| reviewed_at | timestamp | When review completed |
| status | enum | open, reconciled, closed, escalated |
| reconciliation_round | integer >= 0 | Completed author-plus-independent-review passes across this cycle; normally 0..2 |
| findings | array, 0..n | Complete original findings of this review |
| product_owner_approval | enum | pending, approved, rejected |

A new review ID never resets a gate's review-round count or erases previous blockers.

## Required finding fields
A finding belongs to exactly one logical review. Its logical key is (project_id, review_id, finding_id); revision distinguishes snapshots.
| Field | Type / format | Meaning |
|---|---|---|
| finding_id | string | Unique within review |
| severity | enum | critical, high, medium, low; retain original severity |
| finding | string | Concrete issue |
| evidence | reference/text | Inspectable source or test gap |
| impact | string | Consequence |
| recommendation | string | Preferred correction |
| alternative | string | Alternative or explicit explanation why none is appropriate |
| confidence | enum | low, medium, high |
| resolution_status | enum | open, resolved, accepted_risk, deferred |

## Optional and conditional finding fields
| Field | Type / format | Required when |
|---|---|---|
| classification | enum accept/modify/reject/investigate | Every finding after author reconciliation |
| rationale | string | Classification is supplied or resolution_status is not open |
| resolution_ref | reference | resolved; actual fix or evidence-backed rejection decision |
| verification_ref | reference | resolved by a fix; also required for any material rejection, with independent evidence |
| followup_ref | reference | deferred; tracked action and revisit trigger |
| risk_acceptance | Product Owner decision object | accepted_risk on high/medium/low; forbidden for critical |
| rejection_approval | Product Owner decision object | reject on critical/high |

A Product Owner decision object requires approved_by (the Product Owner's identity), approved_at (timestamp), approval_ref (canonical approval reference or immutable HTTPS source), rationale (string), and scope (object). scope requires project_id, gate_id, reviewed_ref (full SHA), finding_ids (nonempty array), action (risk_acceptance or rejection), and risk (string identifying what is accepted or disproven). Identity, gate, revision, action and finding IDs must match the decision's subject. Decision time cannot predate the reviewed finding. References must demonstrate an actual direct human decision, not a model's assertion.

## Optional and conditional review fields
| Field | Type / format | Required when |
|---|---|---|
| approved_by | string | approved/rejected; actual Product Owner identity |
| approved_at | timestamp | approved/rejected; at/after reviewed_at |
| approval_ref | reference | approved/rejected; inspectable direct Product Owner decision |
| decision_scope | object | approved/rejected; project_id, gate_id, reviewed_ref and action baseline/release/merge |
| related_review_refs | list of canonical review snapshot references | Relating reviews of the same gate |
| previous_revision_ref | canonical review snapshot reference | revision > 1; immediately preceding snapshot |
| pending_reconciliation_round | integer >= 1 | Author update awaiting independent check; equals reconciliation_round + 1 |
| additional_review_authorization_ref | approval reference | completed or pending round > 2; explicit bounded Product Owner request for extra verification |

Pending approval must omit approved_by, approved_at, approval_ref and decision_scope. Applied decision_scope must match the review's project, gate and exact reviewed_ref; the action must be expressly authorized. Baseline approval is not implicit merge permission. A decision cannot approve future substantive revisions.

## Direct human authority
The Product Owner personally makes baseline/governance/release/merge decisions, material rejection decisions and eligible risk-acceptance decisions. Models may propose changes and dispositions, but cannot supply those approvals or accept material risk. Temporary model permissions are revoked. This contract has no delegation mode: authority_mode, delegation and the former delegation fields are unsupported and invalid under the common unknown-field rule. Metadata cannot restore that authority. A human's instruction to edit or obtain a review is not gate approval.

## Classification, resolution and review status
Classifications map exactly to protocol ACCEPT/MODIFY/REJECT/INVESTIGATE:
- accept: implement the recommended correction.
- modify: implement a justified alternative.
- reject: dispute the allegation with evidence; material rejection requires direct Product Owner sign-off and independent verification.
- investigate: evidence/disagreement remains; resolution_status stays open.

A classification does not prove resolution:
- open: no valid fix/decision yet.
- resolved: verified fix with resolution_ref and verification_ref; or evidence-backed rejection (material rejection additionally requires rejection_approval and independent verification).
- accepted_risk: direct Product Owner acceptance for high/medium/low only; never means fixed.
- deferred: tracked work; any material finding still blocks. Deferral cannot clear Critical findings.
For a Critical rejection, independent evidence must demonstrate the alleged risk does not exist. A preference to tolerate it, a new label or a downgrade is not disproof and cannot clear the original Critical gate.

Review status: open = review/reconciliation incomplete; reconciled = dispositions recorded, no investigate, approval pending; escalated = unresolved material disagreement sent to Product Owner; closed = reconciliation complete and direct Product Owner approved/rejected the gate. A rejected gate cannot permit merge. Reviewed findings and previous snapshots remain immutable evidence; revisions use Common's predecessor rules.

Review types: architecture = design before build; implementation = built behavior; security = focused safety review; release = readiness decision; retrospective = lessons learned. All use the same finding model. Confidence describes evidence strength, not approval authority.

## Gate invariants
- Critical findings block until validly resolved. accepted_risk and risk_acceptance are invalid for Critical, even with a genuine Product Owner signature; deferred/open Critical also block.
- High findings block until validly resolved or validly accepted_risk by the Product Owner directly. Missing/invalid decisions or verification cannot clear a gate.
- Derive critical_open_count as the count of Critical findings not validly resolved. Derive high_open_count as the count of High findings neither validly resolved nor validly accepted_risk. Do not store those counts.
- Approval is invalid unless status=closed, both derived counts are zero, no investigate remains, all previous reviews' outstanding material findings are accounted for, and the Product Owner's exact-revision decision is present.
- Reconciled/closed requires at least one completed pass, no pending pass, and classification/rationale for every finding. Closed requires approved/rejected; reconciled requires pending.
- Normally at most two completed author/reviewer passes. Further autonomous rounds are forbidden; escalate to the Product Owner. An explicitly requested extra verification requires additional_review_authorization_ref identifying the human instruction, purpose, permitted number of extra passes and exact commit being verified. Only those extra passes are permitted. Such a request grants no approval or risk-acceptance authority.
- Independent review must inspect the actual candidate. Later substantive changes require renewed review and direct approval. Recording a response/status update without changing normative content is administrative and does not assert that a later document-storage commit was itself independently reviewed.
- Original severity/evidence stays in history. Neither removing a finding, moving it to a new review, an operational exception status, a metadata key nor a severity relabel can bypass a Critical blocker.
- Historical "Medium-High" confidence prose is preserved verbatim; map it conservatively to medium with rationale when serializing.
- Human decision authenticity, reference existence and fix effectiveness require inspection; schema shape alone cannot prove them.

## Extension rules
Use metadata.project_subtype with a valid Core review_type. Extensions cannot add approval authorities, permit Critical-risk acceptance or weaken gate rules.

## Valid synthetic verified-fix example
The example records a resolved finding and awaits direct Product Owner approval. Fictional references illustrate shape only.

```json
{
  "contract_version": "0.2.0",
  "review_id": "RV-IT-001",
  "revision": 1,
  "gate_id": "incident-tracker-mvp",
  "project_id": "incident-tracker",
  "review_type": "architecture",
  "reviewed_version": "0.1.0",
  "reviewed_ref": "0000000000000000000000000000000000000000",
  "reviewer": "independent-reviewer",
  "reviewed_at": "2026-10-02T23:00:00Z",
  "status": "reconciled",
  "reconciliation_round": 1,
  "product_owner_approval": "pending",
  "findings": [
    {
      "finding_id": "H-1",
      "severity": "high",
      "finding": "Blocked state accepted without reason.",
      "evidence": "test-run:incident-tracker/IT-WF-007#run-007-000",
      "impact": "State history cannot explain blocked work.",
      "recommendation": "Require a reason before transition.",
      "alternative": "Use a documented reason captured through another validated input.",
      "confidence": "high",
      "classification": "accept",
      "rationale": "Reason validation matches the workflow rule.",
      "resolution_status": "resolved",
      "resolution_ref": "https://github.com/example/incident-tracker/commit/1111111111111111111111111111111111111111",
      "verification_ref": "test-run:incident-tracker/IT-WF-007#run-007-001"
    }
  ]
}
```

## Invalid High acceptance example
accepted_risk lacks the required direct Product Owner risk_acceptance decision. The High blocker remains 1.

```json
{
  "contract_version": "0.2.0",
  "review_id": "RV-IT-002",
  "revision": 1,
  "gate_id": "incident-tracker-mvp",
  "project_id": "incident-tracker",
  "review_type": "architecture",
  "reviewed_version": "0.1.0",
  "reviewed_ref": "0000000000000000000000000000000000000000",
  "reviewer": "independent-reviewer",
  "reviewed_at": "2026-10-02T23:00:00Z",
  "status": "reconciled",
  "reconciliation_round": 1,
  "product_owner_approval": "pending",
  "findings": [
    {
      "finding_id": "H-1",
      "severity": "high",
      "finding": "Blocked state accepted without reason.",
      "evidence": "test-run:incident-tracker/IT-WF-007#run-007-000",
      "impact": "State history cannot explain blocked work.",
      "recommendation": "Require a reason before transition.",
      "alternative": "Use a documented reason captured through another validated input.",
      "confidence": "high",
      "classification": "accept",
      "rationale": "Reason validation matches the workflow rule.",
      "resolution_status": "accepted_risk"
    }
  ]
}
```

## Invalid Critical acceptance example
Even assuming the fictional Product Owner decision is authentic and all references resolve, Critical risk acceptance is prohibited. The Critical blocker remains 1.

```json
{
  "contract_version": "0.2.0",
  "review_id": "RV-IT-003",
  "revision": 1,
  "gate_id": "incident-tracker-mvp",
  "project_id": "incident-tracker",
  "review_type": "architecture",
  "reviewed_version": "0.1.0",
  "reviewed_ref": "0000000000000000000000000000000000000000",
  "reviewer": "independent-reviewer",
  "reviewed_at": "2026-10-02T23:00:00Z",
  "status": "reconciled",
  "reconciliation_round": 1,
  "product_owner_approval": "pending",
  "findings": [
    {
      "finding_id": "C-1",
      "severity": "critical",
      "finding": "A core safety check remains broken.",
      "evidence": "test-run:incident-tracker/IT-WF-007#run-007-000",
      "impact": "State history cannot explain blocked work.",
      "recommendation": "Require a reason before transition.",
      "alternative": "Use a documented reason captured through another validated input.",
      "confidence": "high",
      "classification": "accept",
      "rationale": "Reason validation matches the workflow rule.",
      "resolution_status": "accepted_risk",
      "risk_acceptance": {
        "approved_by": "demo-product-owner",
        "approved_at": "2026-10-02T23:04:00Z",
        "approval_ref": "approval:incident-tracker/DEMO-RISK-001",
        "rationale": "Demo acceptance cannot waive Critical findings.",
        "scope": {
          "project_id": "incident-tracker",
          "gate_id": "incident-tracker-mvp",
          "reviewed_ref": "0000000000000000000000000000000000000000",
          "finding_ids": [
            "C-1"
          ],
          "action": "risk_acceptance",
          "risk": "Core safety check remains broken."
        }
      }
    }
  ]
}
```

## Valid synthetic direct baseline approval
Assume an independent reviewer inspected this exact corrected SHA, earlier material findings are all verified resolved, and DEMO-BASELINE-001 is the Product Owner's actual baseline decision. Fictional examples are not real approvals; merge still needs its own explicit authorization.

```json
{
  "contract_version": "0.2.0",
  "review_id": "RV-IT-004",
  "revision": 1,
  "gate_id": "incident-tracker-mvp",
  "project_id": "incident-tracker",
  "review_type": "release",
  "reviewed_version": "0.1.0",
  "reviewed_ref": "1111111111111111111111111111111111111111",
  "reviewer": "independent-reviewer",
  "reviewed_at": "2026-10-02T23:00:00Z",
  "status": "closed",
  "reconciliation_round": 1,
  "product_owner_approval": "approved",
  "findings": [],
  "approved_by": "demo-product-owner",
  "approved_at": "2026-10-02T23:05:00Z",
  "approval_ref": "approval:incident-tracker/DEMO-BASELINE-001",
  "decision_scope": {
    "project_id": "incident-tracker",
    "gate_id": "incident-tracker-mvp",
    "reviewed_ref": "1111111111111111111111111111111111111111",
    "action": "baseline"
  }
}
```

Boundary checks: substituting a model identity for approved_by fails; adding authority_mode/delegation fails; a genuine Critical risk acceptance fails; a High deferred finding still blocks; a Critical rejection without independent disproof fails; round 3 without explicit additional-review authorization fails.
