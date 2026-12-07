# Temporary approval delegation

- Version: 0.2
- Status: Approved policy design; operational activation BLOCKED
- Approval record: RV-015
- Owner: Product Owner
- Date: 2026-10-03
- Decision ledger: an issue in the private development repository
- Change record: [ADR-0005](../decisions/ADR-0005_ROUTINE_DECISION_DELEGATION.md)

## Purpose and precedence
This policy concerns temporary approval on the Product Owner's behalf, not worker handoff. A worker handoff neither needs nor creates a delegation grant. Ordinary work already authorized by the user continues under that authorization. A delegated decision is a limited operational choice, never a Factory Core gate approval, human sign-off or risk acceptance.

The approved Review Protocol and ReviewRecord contract control all gates. ADR-0003's withdrawn delegation remains withdrawn. This is a new, narrower proposal; no historical grant is revived. Until the Product Owner approves this policy and activation prerequisites are verified, record proposals only. Even after approval, a separate explicit grant is required for each absence.

## Permitted decisions: closed allowlist
Only the intersection of this list and the user's explicit grant is eligible. Every decision must be Low risk, reversible, within an already authorized task and budget, and satisfy the assessment controls below.

| ID | Eligible operational choice | Hard boundary |
|---|---|---|
| D1 | Choose among equivalent internal draft wording, layout or formatting alternatives | No publication, behavior/contract changes, confidentiality change, business commitment or alteration of evidence |
| D2 | Defer a Low polish finding to a named backlog item | Keep original severity/evidence; no risk acceptance, false resolution, gate clearance or change to acceptance criteria |
| D3 | Reorder already authorized tasks within one milestone | No new task, milestone, WIP slot, business priority, deadline, dependency bypass, spending or scope change |

Everything not listed is reserved. Medium/High/Critical severity, uncertain severity or a consequential tradeoff is ineligible. Broad wording such as "approve everything" is constrained to this list and does not override exclusions.

## Always reserved to the Product Owner
- Critical matters. Existing policy forbids accepting unresolved Critical risk altogether. Only verified elimination, or independently proven absence plus direct human rejection sign-off, can clear the finding.
- All risk acceptance, rejection of Critical/High findings, consequential business or architecture tradeoffs, user acceptance, baseline/governance/ADR/policy changes, release, deployment, merge and public publication.
- Spending, purchases, credit resets, permissions, credentials, destructive/irreversible operations, confidential-data decisions, new scope, grant extensions and changes to the assistants' own authority.

The two assistants' agreement cannot override a reserved decision. A grant naming a reserved item is invalid for that item; log HOLD and request the user's direct decision.

## Activation prerequisites and identity
Current state: BLOCKED. Comments posted through shared credentials do not establish who approved a decision: an account name, a quoted grant, model markers, timestamps or a hash do not prove a human authored the approval. The decision ledger is an audit mirror, not an authority source. The current bridge cannot independently authenticate a delegation grant.

Before activation, implement and independently test a trusted authorization mechanism outside either model's control. It must distinguish actual human input from model output; bind the human grant to its exact terms, unique ID, expiry and revocation state; make those records independently verifiable by both assistants; and reject records an assistant can create or alter as if human. Examples are a human-only signing key with independently verified signatures, or an authenticated human-input service with model write access excluded. These are requirements, not implemented capabilities. A separate bot username or a PR review using the same shared credentials is insufficient.

The same mechanism must bind each model assessment to its actual provider/session or run and candidate, so one model's summary cannot substitute for the other's response. Operator-approved validation evidence and direct Product Owner activation approval are required. This proposal does not retrofit identity guarantees onto old records or invalidate direct user instructions observed in their original chat; it forbids using an assistant's GitHub transcription alone as authorization.

## Grant terms
A valid grant records all of: grant ID; verified human source/reference; exact project/task scope; allowed D1/D2/D3 subset; UTC start and end; maximum five decisions; spending cap zero; reversible actions only; designated executor; designated originating chat plus canonical revocation channel; authorization mechanism/version and verification evidence. Maximum duration is one hour; shorter user limits prevail. Any missing term means HOLD, not an inferred grant. Requests exceeding these limits require a new policy decision by the user, not model interpretation.

Grant states: DRAFT → VERIFIED → ACTIVE → EXPIRED or REVOKED. Only the trusted mechanism can attest VERIFIED/ACTIVE; models cannot set those by writing a ledger entry. A fresh verified grant is needed after expiry. No automatic renewal. Activation approval of the mechanism is not a standing grant.

## Decision flow
1. Write one immutable candidate packet: decision ID, grant ID, allowlist item, exact action/alternatives, source SHA, exact affected paths, original severity, evidence, expected result, rollback and candidate digest. Digest covers canonical UTF-8 JSON with sorted keys containing the action, source SHA, grant ID and evidence content digests. Store the canonical bytes. Any changed input creates a new candidate and invalidates prior assent.
2. Codex and Claude each inspect the actual candidate and evidence, record separate explicit AGREE or HOLD, reasoning, conflicts and authenticated provenance. Both responses must name the same candidate digest. Silence, missing capacity, unavailable evidence or vague assent means HOLD.
3. Each assessment must be completed before viewing the other's conclusion. The future mechanism must enforce separate assessment storage until both are submitted. Merely promising blindness in a shared conversation is not enforcement. No production delegated approval until this is tested.
4. Require at least one assessor who neither authored, materially specified nor revised the affected artifact or its acceptance criteria. A task assignment alone is not material specification; prescribing the substantive solution or relevant acceptance criteria is. An author's preference may count as assent but never as independent verification. If both are contributors, HOLD for the Product Owner; a third opinion cannot remove the requirement for both named assistants' assent.
5. An author/material contributor cannot serve as both agreeing assessor and executor. Assign the uninvolved assistant as executor only if it has the appropriate existing access; otherwise HOLD. Do not broaden tools or permissions to satisfy this condition.
6. Immediately before execution, the trusted mechanism rechecks exact candidate, both authentic assessments, independent review, live grant, unused decision budget and revocation; atomically reserves the decision ID against duplicate execution. If unavailable, HOLD. One failed/held attempt per candidate; no automatic resubmission or changes solely to obtain assent. A renewed attempt after disagreement requires direct user instruction.
7. Execute the reserved bounded action once, record actual result and verification, and consume the reserved decision count whether successful or failed. On an ambiguous outcome, reconcile external state before any user-authorized retry. No success assertion without evidence. Execution must begin and complete within the grant; if completion cannot fit, HOLD.

These requirements describe the activation design. No atomic reservation, identity service or separate assessment storage is implemented by this document. Existing draft discussions are advisory, not delegated approvals.

## Revocation and return
An explicit user return or revocation in the originating chat or registered revocation channel ends authority immediately. Any new human activity elsewhere in the project, or uncertainty about presence/identity, suspends authority pending direct clarification. Do not require the user to repeat a revocation in GitHub. The trusted mechanism must make observed revocation visible to both assistants before another decision can execute; if it cannot guarantee that, remain inactive.

At expiry/revocation stop new approvals and actions relying on the grant. Preserve drafts. For an external operation already started, record the outcome as pending until known, attempt only a preauthorized safe stop/rollback and never claim cancellation without evidence. A follow-on handoff cannot extend this grant; only separate direct authorization supports continued work after it ends.

## Audit and return report
Append decision events to the decision ledger: grant and decision IDs, UTC times, human-source reference, candidate digest/SHA, original severity, both actual assessments and conflict disclosures, executor, grant verification, reservation, action/result revision, checks, rollback and pending user decisions. Each model-authored record must say model, role, run/session reference and candidate; safe public logins are allowed, secrets/private account IDs are not.

Copy source text with comment URLs and created/updated timestamps into versioned evidence; hash the captured content. This supports integrity checking, not proof of human origin. Issue comments can be edited/deleted by authorized users and are not tamper-proof. Corrections append and identify the original.

On return provide one list of completed approvals/actions, both assessments, evidence, checks, reversibility, held/rejected decisions and remaining user decisions. If capacity is unavailable, the authority still expires; reporting waits and is explicitly marked delayed when recovered.

## Concrete examples
- User grants D1, correct identity/bounds, two valid assessments, no conflicts: choose the named internal draft layout and log it.
- Both models agree to merge: HOLD; merge is reserved.
- Grant expires while Claude is assessing: HOLD; agreement after expiry cannot revive it.
- Same owner username posts "approved": HOLD unless independently verified human provenance exists.
- Claude alone has capacity: continue separately authorized work; new delegated approval waits.
- Both models materially wrote the affected artifact: HOLD for direct user decision.
