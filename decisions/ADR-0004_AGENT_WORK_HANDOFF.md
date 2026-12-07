# ADR-0004 — Usage-driven work handoff

- Version: 0.2
- Status: Accepted; read-only pilot only
- Approval record: RV-015
- Date: 2026-10-03
- Owner: Product Owner
- Run ledger: an issue in the private development repository

## Separate purpose
Transfer already authorized bounded work when usage is low. This neither creates nor requires approval delegation. Delegated operational decisions belong exclusively to ADR-0005 and its decision ledger. The initial pilot uses one coordinating Codex session, its scheduled monitor and the existing read-only Claude bridge. No workflow, token or repository-write permissions are changed.

The pilot may request analysis/review/drafts in comments. Only Codex writes the proposal branch. A writable worker is a separate future implementation requiring architecture review and direct approval before permission changes/merge.

## Dispatch packet and ownership
Only the coordinating Codex session may dispatch pilot work. Its manual and scheduled turns share the same ledger; other sessions/operators must not dispatch the same deliverable. A second dispatcher or duplicate suspends the task for investigation. Deterministic ID is task ID + full source SHA + deliverable key. An existing ID prevents another dispatch, including an apparently failed delivery.

States and actors:
| State | Meaning and allowed transition |
|---|---|
| CHECKPOINTED | Codex captures current task, evidence and authorization |
| OFFERED | Codex logs intent before a single dispatch; records delivery or ambiguity |
| ACKED | Claude verifies actual checkout SHA and acknowledges that packet; Codex records the observed response |
| RESULT_RECEIVED | Codex captures the completed result after remote execution is terminal |
| CLOSED | Codex verifies/reconciles evidence and records disposition; this is not gate approval |
| PAUSED_AWAITING_PO | Codex records missing evidence, unknown remote state, duplication or conflict and asks for direct user direction |
| ABANDONED | Only direct user instruction plus verified terminal execution permits Codex to abandon/release ownership |

No automatic lease stealing. Timeout alone cannot release ownership. On terminal failure with no result, pause; do not retry automatically. Known limitation: the current comment bridge has no atomic claim or protected single-writer lease. This single-chat restriction reduces races but does not enforce exclusion against other actors. Do not describe it as guaranteed duplicate prevention. Mechanical exclusion is mandatory before writable-worker activation.

## Pilot sequence
1. Check current task and actual usage. At <=20% remaining in an applicable window checkpoint. Unknown usage does not trigger automatic handoff: record unknown and notify the user in the coordinating session. A direct user-authorized review, such as a pull request's verification, may proceed independently of a usage trigger.
2. Capture task ID, authorization provenance (direct user instruction or valid decision ID), source SHA/branch, goal, work done, evidence/checks/failed attempts, one next deliverable, safe input classification, permitted access and stop conditions. No task means no dispatch.
3. Set a packet expiry at most one hour from capture, never later than an explicit user deadline or grant expiry. This expires the dispatch packet, not the user's underlying task instruction. Immediately before dispatch recheck latest user direction, revocation, PR/issue state and source branch head. Mismatch/expiry means HOLD. Delegation-dependent work requires live verified grant provenance; such dispatch is currently disabled because delegation is inactive.
4. Check existing deterministic ID, comments and runs; record OFFERED before sending once. Ambiguous send means pause and inspect actual delivery. Never repeat blindly.
5. Worker verifies actual checkout against packet SHA before analysis, stops on mismatch and quotes its command/output. Freeze the proposal branch during the review. The GitHub issue_comment run's head_sha can be the workflow's main SHA rather than the PR checkout; never treat it alone as the inspected revision. Retain actual checkout/run evidence and the model's attestation separately. If checkout cannot be independently established, label evidence unverified and do not treat it as a verified gate.
6. Claude owns that analysis until terminal execution; Codex does not edit the same deliverable meanwhile. At 30 minutes without a result, inspect status and record a pause/notice if unresolved. Never assume stopped because capacity is unavailable.
7. On terminal completion, capture exact final comment text, URL, created/updated times and SHA-256 digest in versioned review evidence. Recheck current branch head and task authorization at consumption. A changed/superseded input is informational only, marked UNREVIEWED — not for adoption until reviewed against the current candidate. Any unassessed draft carries the same label.
8. Codex assesses a Claude-authored deliverable independently only if Codex did not author, materially specify or revise that artifact/its acceptance criteria. Generic task assignment alone is not authorship; prescribing the substantive solution is. Otherwise obtain an uninvolved reviewer or escalate to the Product Owner. Neither author self-verification nor two authors' agreement is independent review.
9. Follow approved gates and the two-pass cycle cap. No merge or governance approval is granted by handoff completion.

## Monitoring and failure visibility
The enabled monitor checks every 30 minutes while the app, tools and usage are available. Each executed check appends a unique sequential run ID, UTC time, expected next check, usage or unknown, task/owner/state, source/result SHA, dispatch/action links, checks, failure and next action in the run ledger. Reserve IDs by reading the latest record in the coordinating session; this is a convention, not a cross-actor lock.

Notify the user in the coordinating session for meaningful progress, completion, failure or needed action; remain quiet for unchanged/no-op state. A PAUSED_AWAITING_PO record names the reason and a 30-minute next inspection deadline; the deadline never grants authority to proceed. An unchanged pause does not repeatedly notify or consume review passes.

Skipped scheduled checks cannot log themselves. On recovery, compare the last expected-check time with the actual clock and append an observed gap, not invented runs. If both assistants lack capacity, progress and notices may be delayed; user can inspect the ledger and Actions directly. No guaranteed independent watchdog is configured.

## Bounds and data handling
One outstanding request; one deliverable; current bridge maximum 32 turns; no automatic retry, new scope, purchases or usage resets. A 30-minute threshold is investigation timing, not an enforced wall-clock kill. No monetary cap is claimed. Inputs and logs follow DATA_HANDLING: no credentials, secrets, employer-confidential or unauthorized customer/private data.

Issue comments are editable/deletable; logs are auditable, not immutable against administrators. Capture evidence in versioned commits and append corrections; hashes detect content changes but do not prove identity or correctness.

## Pilot evidence and writable-worker prerequisites
Track dispatch, acknowledgment, terminal result, source-revision evidence and independent reconciliation. A configured schedule is not a successful scheduled execution. Before proposing writable activation, demonstrate at least three completed read-only runs (including at least one actual scheduled monitor reconciliation), a clean ledger, and documented checks for duplicate, stale-head, expiry, unknown-state and timeout behavior. Runtime proof and manual policy walkthroughs must be labeled separately.

A later worker needs mechanical single-writer exclusion, exact revision validation, narrowly scoped credentials and paths, bounded wall-clock runtime, validated output and an identity mechanism. It must not receive merge or approval powers. No implementation is authorized merely by this ADR.
