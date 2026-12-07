# AI Collaboration Efficiency Standard

- Version: 0.3
- Status: Proposed
- Owner: Product Owner
- Last updated: 2026-10-03
- Governing relationship: complements `REVIEW_PROTOCOL.md`. `REVIEW_PROTOCOL.md` is the sole authority for review-pass limits and gate authority. Where another rule appears inconsistent, use the interpretation that requires more Product Owner control or fewer autonomous actions until the Product Owner approves an explicit change.

## Purpose
Use ChatGPT, Claude, deterministic automation, and ChatGPT Work only where each adds distinct value. Minimize duplicate reasoning, repeated context loading, unnecessary review loops, and avoidable execution sessions without weakening independent review, safety, evidence quality, or Product Owner authority.

## Governing principle
Use deterministic systems for facts and repeatable checks, ChatGPT for synthesis and execution planning, Claude for independent judgment at material gates, Work for batched execution, and the Product Owner for consequential decisions. Never spend model capacity reproducing work already established by an authoritative artifact.

Every AI call should have a reason the previous layer could not reliably perform the task.

## 1. Roles and non-duplication
- **Product Owner:** final authority for scope, material risk acceptance where allowed, governance changes, baseline/release/merge approval, and consequential tradeoffs.
- **ChatGPT:** primary architect/orchestrator, synthesis layer, reconciliation owner, and execution-plan author.
- **Claude:** independent reviewer/challenger at defined gates; not a routine duplicate architect.
- **ChatGPT Work:** batched execution environment for substantial repository/file changes, testing, or multi-step implementation.
- **Deterministic automation:** first choice for checks that can be expressed reliably as scripts, schemas, tests, linters, or assertions.

Do not ask two AI systems to perform the same task independently unless independence is itself the purpose of the gate.

### Zero-model mechanical path
A Routine change may use deterministic checks without ChatGPT or Claude only when the change is provably mechanical and non-semantic, does not cross a classification floor, and does not affect governance/control text, contracts/schemas, workflows, permissions, security/data-handling controls, or externally observable behavior.

Examples include formatting-only edits, exact link repair, generated index refreshes, and exact registry synchronization from an authoritative source. If judgment is required to determine meaning or correctness, route upward to ChatGPT or the applicable review path.

## 2. Risk-based review classes
Classify the change before selecting the review path. Classification floors can raise a class but never lower it.

| Class | Typical examples | Default path |
|---|---|---|
| Routine | formatting, registry maintenance, typo/wording fixes outside control documents, non-semantic refactors, low-risk documentation corrections | deterministic checks; ChatGPT only when judgment is needed; no Claude by default |
| Material | contracts, schemas, workflow logic, data-model changes, integrations, automation behavior, architecture changes, ADRs, workflow/configuration changes | one bounded Claude independent review; delta verification only when required by §6 |
| Critical | authentication, permissions, credentials, security boundaries, destructive actions, consequential/autonomous behavior, delegation/approval authority, semantic governance-control changes | strong independent review, stronger deterministic evidence, direct Product Owner gate |

### Classification floors
The following are minimums:
- Any semantic change under `governance/`, `decisions/`, `.github/workflows/`, contract/schema definitions, or permission/credential/authentication configuration is **at least Material**.
- Any semantic change to approval authority, risk acceptance, review limits, delegation, autonomous action, credentials, permissions, security boundaries, destructive behavior, or data-handling controls is **Critical regardless of path**.
- A purely editorial change to a control document remains **at least Material** so it cannot bypass review solely because it is described as wording.
- A "material boundary" means any classification-floor hit or any change to behavior, contracts, schemas, permissions, authority, security, or externally observable system outcomes.

When uncertain, use the higher class. Claude may and must report an observed under-classification or scope/class mismatch. A reviewer may raise the class; it may not lower the declared class during the same gate without Product Owner-backed evidence.

## 3. Model routing by review class
Model selection must be explicit; do not assume Claude automatically selects the appropriate top-level model for the task.

| Work type | Default model tier | Routing rule |
|---|---|---|
| Routine | no Claude | use deterministic checks and ChatGPT only when judgment is needed unless a material boundary is crossed |
| Material initial review | standard strong reasoning model (currently Sonnet-class) | preserve independent judgment and architecture/implementation reasoning |
| Material delta verification | strong reasoning tier by default during the first three policy milestones; efficient tier is pilot-only | efficient tier may be used only for a narrow, objective delta with a recorded routing reason and no unresolved High/Critical, security, governance-authority, or architecture-semantic judgment |
| Critical review or Critical/High verification | standard strong reasoning model minimum; strongest/deeper reasoning tier when justified and available | never silently downgrade merely to save usage |

Additional rules:
- Routing is by **capability tier**, not a permanently hard-coded model version; model names may change.
- For the first three milestones under this policy, default Pass 2 to the strong tier. After three milestones, calibrate efficient-tier routing using representative historical delta packets before broadening its use.
- If an efficient-tier reviewer determines the task requires stronger judgment **before issuing substantive finding dispositions**, it may return `ESCALATE-TIER`; the strong-tier continuation owns the same pass and both executions are logged.
- If the efficient-tier reviewer already issued substantive RESOLVED/PARTIAL/UNRESOLVED judgments or new findings, a subsequent strong-tier review is a second substantive model judgment and cannot be silently counted as the same pass.
- If the preferred efficient model is unavailable or the task proves ambiguous, route upward in capability rather than widening the number of review passes.
- Record the actual model used and any routing rationale in review telemetry.
- Model routing does not change review authority: no model may approve a Product Owner gate.
- Automatic workflow routing should not be activated until the classification floors and review metadata are enforceable; until then, routing is explicit in the review request/workflow configuration.

## 4. Artifact-first context and standard review packets
GitHub artifacts are authoritative project memory. Prefer exact artifacts and diffs over conversation history.

Every packet includes machine-checkable identity fields:
- `REVIEW ID`,
- `CYCLE ID`,
- `PASS`,
- review class,
- exact candidate SHA,
- exact base SHA/range,
- `DATA TOUCHED: yes|no`,
- routing rationale when an efficient tier is requested.

The normal cycle is **Pass 1 = initial independent review** and, when required, **Pass 2 = delta verification**. `extra` is valid only with an explicit Product Owner instruction reference permitted by `REVIEW_PROTOCOL.md`.

A Claude initial-review packet should contain only:
- review/cycle/pass identity,
- review class,
- project/milestone,
- exact candidate/base revision,
- exact files/directories in scope,
- governing ADRs/policies,
- bounded review questions,
- explicit non-goals,
- required output format.

The first independent Claude review receives requirements, constraints, governing artifacts, and the candidate itself, but not ChatGPT's preferred conclusion or a persuasive summary that could anchor the reviewer.

Bounded scope must never suppress a serious risk: Claude should report any Critical/High risk it notices outside scope in one concise line and may recommend reclassification/escalation. It should not broaden into unrelated Medium/Low exploration.

If `DATA TOUCHED: yes`, the packet must include `governance/DATA_HANDLING.md` or the directly applicable data-handling control as a governing reference.

### Initial review packet template
```text
REVIEW ID: <RV-###>
CYCLE ID: <stable cycle id>
PASS: 1
REVIEW CLASS: <Routine|Material|Critical>
PROJECT: <name>
CANDIDATE SHA: <sha>
BASE SHA: <sha>
DATA TOUCHED: <yes|no>
ROUTING RATIONALE: <required only for efficient-tier use>

SCOPE:
- <files/directories>

GOVERNING REFERENCES:
- <ADR/policy>

QUESTIONS:
1. <bounded question>
2. <bounded question>

NON-GOALS:
- no unrelated redesign
- no implementation unless explicitly requested
- no scope expansion into Medium/Low polish

OUTPUT:
- Critical/High blockers
- required Medium findings
- safe-to-defer items
- any observed out-of-scope Critical/High risk, one line each
- reviewer recommendation: NO-UNRESOLVED-BLOCKERS | BLOCKERS-REMAIN
- git rev-parse HEAD
- git status --porcelain and any candidate/worktree deviation
```

`reviewer recommendation` is advisory evidence only; it is not gate approval, risk acceptance, release approval, or Product Owner sign-off.

### ChatGPT context-restart protocol
When a milestone changes, a chat becomes materially bloated, or the repository has advanced beyond the conversation's reliable working state, prefer a fresh ChatGPT thread rather than carrying forward large historical context.

A restart should reconstruct only the minimum authoritative bundle:
- active project/milestone,
- current head/candidate SHA,
- current manifest and governing ADRs/policies,
- active review record and cycle state,
- open findings and dispositions,
- pending Product Owner decisions,
- last verified SHA,
- next action.

Do not copy long conversation histories when the repository already contains the authoritative state. A restart bundle must not become a second competing source of truth.

## 5. Deterministic-first validation and mandatory preflight
Before invoking Claude, complete the mandatory control preflight. These checks are not optional "where practical":
- required `REVIEW ID`, `CYCLE ID`, `PASS`, class, candidate/base SHA, and `DATA TOUCHED` fields are present,
- declared review class is not below a path/semantic floor,
- candidate SHA matches the intended PR/revision,
- pass number is valid for the cycle,
- any extra-pass Product Owner instruction reference is present and valid under `REVIEW_PROTOCOL.md`.

Record the preflight as checked evidence in the review record. Until automated, a manual checklist is sufficient; do not spend model turns discovering a malformed packet.

Additional deterministic checks should run when applicable:
- schemas parse,
- links resolve,
- identifiers are unique,
- naming rules pass,
- tests succeed,
- status fields are consistent,
- secret-pattern checks pass,
- known invariants hold.

Claude should focus on judgment-heavy work: architecture fit, security reasoning, hidden failure modes, maintainability, ambiguity, and consequential tradeoffs.

CI/script automation for these checks is a planned efficiency improvement, not a reason to create a new review loop by itself.

## 6. Claude review budget, cycle boundaries, delta verification, and pass limits
`REVIEW_PROTOCOL.md` is the sole authority on pass limits.

A **review cycle** is one gate decision over one bounded change set. A normal Material/Critical cycle has at most:
1. **Pass 1 — Independent review.** Broad enough to challenge the candidate within the bounded scope.
2. **Pass 2 — Delta verification, only when needed.** Verify named Medium+ findings against the corrected candidate and scan the changed interactions for newly introduced Critical/High defects.

No model may autonomously start Pass 3. Any unresolved Critical/High issue, material architecture/security change introduced by reconciliation, or other reason for extra verification is grounds to **escalate to the Product Owner**, who may explicitly authorize one bounded extra pass and must provide an inspectable instruction reference.

### Post-review candidate changes
Any diff after the last reviewed/verified SHA must be classified before the gate proceeds.
- A change limited to named finding-fix hunks and necessary adjacent edits may remain in the same cycle and be handled by the applicable delta verification.
- Any unrelated Material/Critical change, scope expansion, or substantive new behavior introduced after the last verified SHA invalidates that SHA for the pending gate.
- The Product Owner then either authorizes a bounded extra pass over the revised candidate or declares a new cycle with a new `CYCLE ID`, `PARENT CYCLE ID`, recorded reason, and exact revised SHA.
- A new cycle is legitimate only because the bounded change set materially changed; it must not be used to reset the pass count for the same unchanged gate question.

### When Pass 2 is unnecessary
Skip delta verification when all of the following are true:
- Pass 1 produced no Medium, High, or Critical finding requiring candidate change or verification,
- no material candidate change was made after Pass 1,
- no governing protocol independently requires verification.

Low-only findings do not justify a second Claude run by default.

The workflow `max-turns` setting is a safety ceiling, not a target. Prompt scope, file count, model routing, and output requirements should control consumption.

## 7. Delta-only reconciliation and anti-ping-pong rules
ChatGPT reconciles all findings in one batch whenever practical. Claude then verifies the batch once when §6 requires Pass 2.

A reconciliation packet should contain factual pointers, not a persuasive closure argument:
- original review ID and cycle ID,
- `PASS: 2`,
- original reviewed SHA,
- corrected candidate SHA,
- exact original finding text/IDs to verify,
- changed files/diff/hunk pointers,
- only the governing references needed for those findings,
- `DATA TOUCHED: yes|no`,
- routing rationale if an efficient tier is requested.

The verifier judges each fix from the corrected diff against the original finding and governing rule. A reconciliation record may be supplied only for factual provenance (commit/file/hunk/decision reference), not as an argument that the finding is already closed.

### Delta verification template
```text
VERIFICATION ONLY
REVIEW ID: <RV-###>
CYCLE ID: <same stable cycle id>
PASS: 2
ORIGINAL REVIEW: <id>
ORIGINAL SHA: <sha>
CANDIDATE SHA: <sha>
DATA TOUCHED: <yes|no>
ROUTING RATIONALE: <required only for efficient-tier use>

VERIFY:
- H-1: <original finding text or exact reference>
- M-2: <original finding text or exact reference>

FACTUAL FIX POINTERS:
- <file/hunk/commit pointer>

REPORT ONLY:
- RESOLVED / PARTIAL / UNRESOLVED per named finding
- any newly introduced or newly observed Critical/High risk, one line each
- reviewer recommendation: NO-UNRESOLVED-BLOCKERS | BLOCKERS-REMAIN
- git rev-parse HEAD
- git status --porcelain and any candidate/worktree deviation

Do not reopen resolved questions.
Do not propose unrelated Medium/Low improvements.
```

No model ping-pong: after the normal two-pass cycle, unresolved material disagreement goes to an empirical test, INVESTIGATE, or the Product Owner. A new review ID cannot reset the cycle.

Low findings should normally be deferred to the Upgrade Registry unless the fix is trivial, local to already-touched files, and introduces negligible risk.

## 8. Work-session economy
Normal chat handles planning, architecture, finding analysis, reconciliation decisions, prompts, screenshots, status checks, and troubleshooting.

Use Work only when substantial execution is required, such as:
- coordinated multi-file changes that cannot be efficiently performed with available direct repository tools,
- local/repository command execution,
- significant implementation,
- test/evidence generation,
- complex artifact production.

Before invoking Work, ChatGPT prepares an execution-ready packet containing:
- files/actions in scope,
- intended changes,
- acceptance criteria,
- tests/checks to run,
- evidence to capture,
- prohibited actions,
- stopping condition.

Work executes the packet; it does not redesign it unless execution exposes a concrete blocker.

Batch by coherent dependency and risk boundary, not by a desire to minimize the raw number of sessions. The planning heuristic is to consolidate foreseeable work into one coherent primary execution and use corrective executions only when justified.

When Work is used, record the cause of any additional session when practical, such as:
- missed requirement,
- legitimate review finding,
- external dependency,
- technical failure,
- Product Owner-directed scope change.

Do not use Work-session count by itself as a performance or quality metric. If direct repository tools can safely perform the bounded edit, prefer them over opening Work solely for file mutation.

## 9. Failure and retry economics
Distinguish infrastructure failure from reasoning failure using observable run evidence.

- If a job fails before meaningful model execution, fix the infrastructure issue and retry once.
- **Meaningful model execution** exists when a run produces a substantive finding disposition, recommendation, or final review report.
- A runtime/transport failure, or a `max-turns` truncation that produces no substantive final report or finding disposition, is treated as an incomplete technical run and may be retried once after correcting or narrowing the scope.
- Hitting the turn ceiling is itself evidence that scope/prompt design should be tightened before retry.
- If a model run completes but the answer is incomplete, tighten the scope/prompt before rerunning.
- Do not rerun merely because a model's conclusion is inconvenient or disagrees with another model.
- Repeated technical failures stop the review loop and move to troubleshooting rather than repeated limited-capacity attempts.
- A successful run is not repeated unless the candidate materially changed, a material blocker remains, or the Product Owner explicitly directs another permitted verification.

A technical retry does not count as an additional reasoning pass when the run log shows no meaningful model execution. A run that issued substantive dispositions does count even if it later terminated unexpectedly or its conclusion is later rejected.

## 10. Approval, Product Owner instruction evidence, stop conditions, and scope control
Group Product Owner decisions at milestone gates only where governing policy permits. Every grouped approval must enumerate each exact SHA/revision and action being approved. Immediate direct approval remains required where existing governance requires it, including governance changes, release/merge, material risk decisions, credentials/permissions, external publication, destructive actions, and other consequential actions.

### Inspectable Product Owner instruction reference
When an extra review pass or other policy exception requires an inspectable Product Owner instruction, the durable reference must directly record:
- the Product Owner's instruction,
- review/audit or cycle ID,
- purpose,
- permitted extra pass count or exception scope,
- exact SHA/revision.

Acceptable forms include a repository review/decision artifact or a PR/issue comment that the Product Owner personally authored or explicitly confirmed. If the instruction originates only in chat, echo it into a durable repository artifact before the extra run. A model-authored comment merely asserting that the Product Owner approved something is not sufficient evidence by itself.

A review cycle stops when:
- no unresolved Critical/High finding remains under the governing protocol,
- required Medium findings are resolved or deliberately deferred with recorded rationale,
- deterministic/manual tests required by the milestone pass,
- reconciliation evidence is stored,
- Product Owner approval is the only remaining gate.

Neither model should invent additional work after the stop conditions are satisfied.

No silent scope expansion: valuable ideas outside the milestone go to the Upgrade Registry unless required to resolve a current material blocker.

## 11. Telemetry and continuous optimization
The canonical telemetry location is the review record under `reviews/` for the relevant cycle.

Record the following for each significant Claude review when available:
- review ID,
- cycle ID,
- pass number,
- declared review class,
- recommended review class if different,
- actual model used,
- routing rationale when an efficient tier is used,
- model turns,
- model-equivalent usage reported by the runtime,
- input/output/cache token counts when the runtime exposes them,
- Pass 1 Medium+ finding count,
- Pass 2 counts of RESOLVED / PARTIAL / UNRESOLVED and any new Critical/High finding.

For the first three milestones under this policy, do not require broader value analytics. After three milestones, use the collected evidence to review:
- whether Material reviews are systematically over-classified,
- whether efficient-tier delta verification is safe enough to broaden,
- whether strong-tier initial review remains justified for all Material semantic work,
- whether additional metrics such as elapsed time, repeated findings, or escaped defects are worth the collection overhead.

### Model-equivalent usage definition
`model-equivalent usage` means the USD-denominated usage estimate/equivalent reported by the model runtime (for example a `total_cost_usd` field). It is a **usage proxy**, not evidence of an actual account charge. Describe actual billed cost only when independent billing/account evidence confirms it.

Do not optimize for raw "findings per dollar/turn" as a gate metric; that can create a Goodhart incentive to narrow important security or Critical reviews. Use telemetry to detect obvious waste—duplicate runs, unnecessary passes, excessive context, repeated findings—not to reward fewer safety findings.

## 12. Reviewer worktree integrity
Every Claude review should report:
- `git rev-parse HEAD`,
- `git status --porcelain`,
- whether the worktree differs from the candidate revision.

If the review runner intentionally restores protected instruction/configuration files from the base branch, note the deviation and review the committed candidate blob for changed protected files rather than silently treating the restored working-tree copy as the candidate. A known runner restoration does not by itself invalidate the review, but it must be visible in the evidence.

## 13. Transport-layer context economy
Review efficiency depends on both the review packet and the transport that delivers it.

- Prefer workflows/configurations that inject only the trigger packet, relevant diff/artifacts, and minimum governing context needed for the gate.
- When a general-purpose GitHub action injects broader PR history or comments, treat that material as background only; authoritative candidate artifacts, the exact trigger packet, and governing references control the review.
- Do not intentionally copy prior model conclusions into a new independent review merely because the transport can include them.
- A dedicated narrow delta-review workflow may be introduced later if measured usage shows the general-purpose transport remains a material context cost.

## 14. Independent multi-model opportunity audits
A deliberate multi-model audit is an exception used for architecture, governance, or retrospectives where independent model diversity has clear value.

- Freeze the same candidate SHA for all independent reviewers.
- Give each genuinely distinct model/model family the same source artifacts, constraints, and audit questions where practical.
- Do not reveal one model's conclusions to another before its independent pass is complete.
- Do not represent multiple personas or repeated passes of the same model as independent multi-model consensus.
- Synthesize only after independent passes finish, preserving consensus, unique findings, and material disagreement.
- Multi-model audits do not grant gate authority and do not bypass normal Product Owner approval.

## Default operating sequence
1. ChatGPT designs and prepares the candidate or execution plan.
2. Determine the risk class and enforce classification floors.
3. Complete the mandatory preflight and applicable deterministic checks.
4. Work performs one coherent consolidated execution batch only if needed.
5. Claude performs Pass 1 for Material/Critical gates using the routed model tier.
6. ChatGPT reconciles findings in one batch.
7. Work applies substantial reconciliation changes only if needed.
8. Classify any post-review diff against the last reviewed/verified SHA.
9. Claude performs Pass 2 only if §6 requires it, using the routed tier under §3.
10. Product Owner makes the consequential gate decision against the exact revision/action.
11. Merge/release only after governing approval requirements are satisfied.
12. Retrospective records only improvements with demonstrated value.

## Efficiency anti-patterns
Avoid:
- asking Claude to reread the entire repository for a small delta,
- asking Work to solve a reasoning problem that can be resolved before execution,
- repeating a successful review without a material candidate change,
- using an LLM for deterministic validation,
- sending Claude ChatGPT's preferred conclusion before the initial independent review,
- opening new review loops for Medium/Low polish,
- resetting pass counts through a new review ID,
- silently under-classifying a change to reduce usage,
- silently downgrading the model tier for Critical/High judgment,
- repeatedly moving the same context between models when an authoritative artifact already exists,
- using raw Work-session count as an optimization target,
- treating model-equivalent usage as actual billed cost without evidence,
- calling repeated same-model passes a multi-model audit,
- carrying an oversized ChatGPT conversation forward when a compact artifact-first restart can recover the state safely.
