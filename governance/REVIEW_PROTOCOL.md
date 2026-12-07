# ChatGPT ↔ Claude Review Protocol

- Version: 0.8
- Status: Proposed
- Supersedes: approved v0.5 only after direct Product Owner approval
- Prior approval record: RV-015
- Owner: Product Owner
- Last reviewed: 2026-10-03

## Purpose
Use independent model review to reduce blind spots without creating uncontrolled scope, model-to-model agreement bias, or unnecessary model/execution consumption.

## Efficiency overlay
`AI_COLLABORATION_EFFICIENCY.md` governs review routing, context minimization, model/Work budgets, delta verification, retry economics, deterministic preflight, and efficiency telemetry. This protocol remains the sole authority on review-pass limits and gate authority.

- Routine changes do not require Claude by default when deterministic checks and ChatGPT review are sufficient and no classification floor raises the change. A deterministic-only mechanical path is permitted only under the strict conditions in the efficiency standard.
- Material changes normally receive one bounded independent Claude review; a delta-only verification occurs only when Medium+ findings or a material candidate change require it.
- Critical changes receive strong independent review and direct Product Owner gating.
- Pass 1 is the initial independent review. Pass 2 is the normal delta verification. No model may autonomously start Pass 3.
- Any reason for additional verification—including unresolved Critical/High findings or a reconciliation change that materially affects architecture/security—must be escalated to the Product Owner. An extra pass occurs only after explicit, recorded Product Owner instruction naming the purpose, permitted pass count, and exact revised commit.
- Claude initial review must remain independent; do not provide ChatGPT's preferred conclusion as a persuasive premise.
- Reconciliation verification should inspect named findings, the relevant diff and changed interactions, and newly introduced/newly observed Critical/High risks rather than reopening the entire design.
- Bounded scope cannot suppress a serious risk: Claude may report an observed out-of-scope Critical/High concern concisely and recommend reclassification/escalation.
- Deterministic preflight must establish packet identity, class floor, candidate SHA, pass validity, and extra-pass authorization evidence before a model review starts.
- If this protocol and another efficiency rule appear inconsistent, use the interpretation requiring more Product Owner control or fewer autonomous actions until the Product Owner explicitly approves a change.

## Severity scale
| Severity | Meaning | Effect |
|---|---|---|
| Critical | Secret/data exposure, destructive risk, or broken core workflow | Blocks merge and release until verified resolution; risk acceptance cannot clear it |
| High | Material correctness, security, privacy, or data-integrity risk | Blocks merge/release until resolved or explicitly accepted by Product Owner |
| Medium | Important quality/maintainability gap | Track and normally fix in the milestone |
| Low | Polish or low-risk optimization | May move to Upgrade Registry |

Critical and High findings are considered material.

## Review-cycle identity and boundaries
A **review cycle** is one gate decision over one bounded change set.

Every cycle has a stable `CYCLE ID`. If a materially different change set must be reviewed after the prior candidate was reviewed or verified, the Product Owner may declare a new cycle with:
- a new `CYCLE ID`,
- `PARENT CYCLE ID`,
- the exact revised SHA,
- a recorded reason explaining why the bounded change set changed.

A new cycle must not be used merely to reset the pass count for the same unchanged gate question.

Any diff after the last reviewed/verified SHA must be classified before the gate proceeds:
- finding-scoped fix hunks and necessary adjacent edits may remain in the same cycle;
- unrelated Material/Critical changes, scope expansion, or substantive new behavior invalidate the prior verified SHA for the pending gate and require Product Owner direction: either an authorized bounded extra pass or a new recorded cycle.

## Standard cycle
1. ChatGPT produces or updates a design/implementation.
2. Classify the change as Routine, Material, or Critical under `AI_COLLABORATION_EFFICIENCY.md`, applying its path/semantic floors.
3. Complete deterministic preflight and other applicable deterministic checks.
4. For Material/Critical work, Claude performs Pass 1: the applicable bounded architecture/implementation review of the exact repository revision. Routine work skips this step unless a floor/material boundary is crossed.
5. Findings are stored in a review record under `reviews/` with a stable `REVIEW ID`, `CYCLE ID`, pass number, reviewed SHA, reviewer, and status.
6. ChatGPT proposes a disposition for each finding:
   - ACCEPT
   - MODIFY
   - REJECT
   - INVESTIGATE
7. ChatGPT documents rationale and updates the artifact when warranted, batching reconciliation when practical.
8. Any REJECT of a Critical/High finding requires direct Product Owner sign-off and evidence. Rejection of a Critical finding must independently demonstrate the alleged risk is absent; it cannot accept an existing Critical risk.
9. Classify any diff from the last reviewed/verified SHA before continuing the gate.
10. Pass 2 occurs only when needed: Claude performs one delta-only verification focused on named Medium+ findings, the changed diff/interactions, and any newly introduced/newly observed Critical/High risk.
11. If Pass 1 produced no Medium+ finding requiring change/verification and the candidate did not materially change afterward, skip Pass 2 unless another governing rule requires it.
12. After Pass 2, unresolved material disagreement escalates to the Product Owner or an empirical INVESTIGATE step. Models must not create a new review ID/cycle to reset the cap.
13. Automated/manual tests run as required by the milestone.
14. The Product Owner personally approves consequential tradeoffs, governance changes and release/merge against the exact reviewed revision/action.

## Review requirements
Within the bounded review scope, Claude should inspect as applicable:
- correctness
- maintainability
- security/privacy
- data integrity
- error handling
- testability
- observability
- cost/complexity
- architecture fit
- unnecessary scope
- missed high-ROI opportunities when the review packet explicitly includes opportunity review

Missed-opportunity exploration is not a default reconciliation task. Broad optimization belongs at architecture milestones or retrospectives, not every verification pass.

## Rules
- Neither model's recommendation is accepted solely because a model produced it.
- Disagreement is useful; unresolved material disagreement becomes INVESTIGATE or escalates.
- Reviews must cite concrete files, logic, assumptions, or test gaps.
- Low-value polish must not block MVP.
- No model may silently make consequential business decisions.
- Every review has a stable review ID, cycle ID, pass number, reviewed commit SHA, reviewer, status, and reconciliation record as applicable.
- Medium/Low findings may be accepted, modified, rejected, investigated, or deferred by ChatGPT with recorded rationale; any consequential tradeoff still requires Product Owner approval.
- No model ping-pong: do not create a new review/cycle merely to reset the pass count.
- A successful review is not repeated without a material candidate change, a remaining material blocker, a governing verification requirement, or explicit Product Owner instruction.
- Infrastructure/runtime failure before meaningful model execution may be retried once after correction; repeated technical failure moves to troubleshooting rather than repeated review attempts. A run that produced substantive finding dispositions counts as a reasoning pass even if it later terminates unexpectedly. A `max-turns` truncation with no substantive final report may be retried once with narrower/corrected scope, using run-log evidence.
- Claude may raise the declared review class when evidence shows under-classification. It may not silently lower the class to save usage.
- Review model routing follows `AI_COLLABORATION_EFFICIENCY.md`; model choice does not alter gate authority.
- Efficient-tier escalation before substantive disposition may continue in the strong tier as the same pass when both executions are logged; once substantive dispositions exist, an additional strong-tier judgment is not silently the same pass.

## Finding format
Finding | Severity | Evidence | Impact | Recommendation | Alternative | Confidence

For delta verification, use the compact resolution format defined by `AI_COLLABORATION_EFFICIENCY.md` instead of restating resolved findings in full.

## Reviewer recommendation terminology
Claude may report only the advisory state:
- `NO-UNRESOLVED-BLOCKERS`, or
- `BLOCKERS-REMAIN`.

Do not use model-authored `PASS`, `APPROVED`, or equivalent gate language. The advisory reviewer recommendation is evidence for the Product Owner; it is not gate approval, risk acceptance, release approval, deployment approval, or merge approval.

## Worktree/revision evidence
Every Claude review should report:
- `git rev-parse HEAD`,
- `git status --porcelain`,
- any known difference between the worktree and the exact candidate revision.

If the review runner restores protected instruction/configuration files from the base branch, the review must note the deviation and inspect the committed candidate blob for any changed protected file. A runner restoration does not authorize reviewing the wrong revision silently.

## Gate authority and closure
- Critical findings cannot be waived, deferred out of the gate, or assigned accepted_risk. They block until the risk is demonstrably eliminated or the allegation is independently disproven. A rejection label or severity downgrade alone cannot bypass this rule; retain the original severity and evidence.
- High findings block until verified resolution or a finding-specific risk acceptance made directly by the Product Owner. Record that person's identity, decision time, rationale, scope and inspectable decision reference.
- Neither model may approve a gate, accept material risk or supply the Product Owner's sign-off. The former temporary model-delegation permissions are revoked; historical records do not confer current authority.
- A fix requires inspectable resolution and verification when verification is required. An author assertion, risk acceptance, expired authorization or approval of another revision is insufficient.
- Review all outstanding findings across related reviews of the same gate; a newer empty review does not erase earlier blockers.
- Risk acceptance for an eligible High finding is separate from baseline/release/merge approval. Direct gate approval names each exact reviewed revision and action; future substantive changes require renewed review and approval.
- Grouped Product Owner approvals, where permitted, must enumerate each exact SHA/revision and each action being approved.

## Product Owner instruction evidence
When an extra pass or policy exception requires an inspectable Product Owner instruction, the durable reference must directly record:
- the Product Owner's instruction,
- review/audit or cycle ID,
- purpose,
- permitted extra pass count or exception scope,
- exact SHA/revision.

Acceptable evidence is a repository decision/review artifact or PR/issue comment that the Product Owner personally authored or explicitly confirmed. If the instruction originates only in chat, it must be echoed into a durable repository artifact before the extra run. A model-authored comment that merely asserts Product Owner approval is not sufficient by itself.

## Review-round limit and user-directed verification
The normal cap is two model reasoning passes in the same cycle: Pass 1 initial independent review and, when needed, Pass 2 delta verification. At that cap, unresolved material disagreement is escalated to the Product Owner; models must not start another autonomous round or reset the count through a new review or cycle ID.

The Product Owner may expressly request an additional bounded independent verification after reviewing the escalation. Record the instruction, purpose, permitted number of extra passes and exact revised commit in the review record. Permission to verify grants no risk-acceptance or merge authority.

For the Factory Core change, the Product Owner explicitly requested one additional verification after restoring permissions and removing Critical-risk acceptance. RV-009 records the instruction and scope. The Product Owner subsequently approved that revision, baseline/governance changes and merge in RV-011; that record identifies the exact reviewed candidate.

## Routine operational delegation — explicit change record
This proposed 0.8 revision preserves the closed D1/D2/D3 allowlist in [Temporary approval delegation](TEMPORARY_APPROVAL_DELEGATION.md), recorded in [ADR-0005](../decisions/ADR-0005_ROUTINE_DECISION_DELEGATION.md). The efficiency standard does not widen delegated authority, repository permissions, approval rights, or autonomous execution.

A permitted operational choice is not a gate approval, material risk acceptance, consequential tradeoff, or human sign-off. All risk acceptance, Critical/High rejection, governance/ADR changes, baseline, user acceptance, release, deployment and merge remain direct Product Owner decisions. Anything outside the allowlist is reserved. ReviewRecord retains its existing no-delegation semantics and fields. Ordinary work already authorized by the Product Owner is not subject to a new dual-assent requirement merely because a handoff occurs.

Current connector attribution cannot prove a direct human grant; the operational mechanism remains BLOCKED unless separately activated under the approved controls. GitHub usernames and model labels alone are not human approval evidence. Policy and activation approvals must be separately recorded; model agreement cannot supply either.
