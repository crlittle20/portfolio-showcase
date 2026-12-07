# Work-Unavailable Fallback Routing Standard

- Version: 0.2
- Status: Proposed
- Owner: Product Owner
- Last updated: 2026-10-03
- Governing relationship: complements `AI_COLLABORATION_EFFICIENCY.md` and `REVIEW_PROTOCOL.md`. `REVIEW_PROTOCOL.md` remains the sole authority for severity, pass limits, and Product Owner gates. While fallback is active, this standard is a narrow exception only to normal reviewer-role routing for Claude-authored implementation artifacts.

## Purpose
Keep Portfolio Factory moving when ChatGPT Work is temporarily unavailable without weakening reviewer independence or widening Claude permissions.

## Modes

### NORMAL
- Sol: architect/orchestrator/reconciliation owner.
- Work: preferred substantial executor when justified.
- Claude: independent reviewer for Material/Critical Sol-authored work.
- Product Owner: consequential decisions and gates.

### CLAUDE_PRIMARY_FALLBACK
- Sol: architect/orchestrator, execution-packet author, scope controller, and independent reviewer of Claude-authored implementation.
- Claude: primary bounded implementation author; Claude may still independently review Sol-authored design/architecture that it did not author.
- Direct repository tools: apply Claude-authored artifacts when the Claude bridge is read-only.
- Product Owner: consequential decisions and gates.

Fallback changes execution routing only. It grants no merge, release, risk-acceptance, permission, credential, delegation, destructive-action, publication, or Product Owner authority.

## Reviewer independence
A model may not be both substantive author and independent reviewer of the same artifact.

When fallback is active:
- If a Sol-authored Material/Critical design or packet contains new material design judgment, Claude reviews that design/packet before using it as the implementation basis. If the packet only translates an already reviewed exact design into execution steps, do not duplicate the design review.
- Claude-authored Material/Critical implementation is reviewed by Sol. For that implementation cycle, Sol review is Pass 1 and Sol delta verification is Pass 2 when needed. A Claude corrective implementation is authorship, not a review pass, and does not reset the cap.
- Critical fallback implementation also requires independently reviewed design/architecture, stronger deterministic evidence, and the direct Product Owner gate. If those independence conditions cannot be met, queue the Critical implementation for restored Work or Product Owner direction.
- Claude may review Sol-authored artifacts during fallback, but never the same artifact/run it authored.

This is the only reviewer-role exception introduced by fallback; all other `REVIEW_PROTOCOL.md` rules continue unchanged.

## Automatic activation from a failed Work attempt
After this standard is approved, fallback may activate automatically for a real execution packet only when:
1. the packet legitimately justifies Work under `AI_COLLABORATION_EFFICIENCY.md`;
2. Work is actually attempted;
3. the platform returns inspectable evidence specifically indicating quota/usage exhaustion, temporary Work unavailability, or capacity/entitlement unavailability; and
4. no meaningful Work execution occurred for that packet.

Automatic activation requires a safe error string or platform result reference. A model-authored assertion alone is insufficient. If inspectable evidence is unavailable, the Product Owner may explicitly activate fallback instead.

Ordinary implementation errors, malformed tasks, repository failures, authentication issues, or unrelated technical failures do not activate quota fallback.

### Partial Work execution
If meaningful Work output exists before failure:
- preserve and inspect the partial output;
- Sol creates a new remainder packet with a new `PACKET ID`;
- if the failure evidence specifically shows quota/capacity/unavailability, the remainder packet may route through fallback without another Work probe during the same task;
- record the predecessor packet/result to prevent duplicate or conflicting work.

## Canonical mode state
The canonical execution mode is an operational GitHub issue named `Execution Mode State`, not a branch file. This avoids automatic policy or `main` changes merely to record routing state.

Each mode transition is recorded as an issue comment containing:
- prior mode and new mode;
- timestamp;
- trigger type (`work_failure`, `work_recovery`, or `product_owner_instruction`);
- `PACKET ID` and task/milestone;
- safe trigger/result evidence reference;
- whether partial Work output existed;
- last Work attempt result;
- next recovery condition.

The issue body may summarize the latest valid mode, but the append-only transition comments are the evidence history. A fresh chat should read the latest valid transition before substantial execution.

A mode-state update cannot change review class, pass limits, permissions, policy, Product Owner gates, merge/release rules, or data-handling controls. If issue state conflicts with evidence, default to NORMAL for consequential execution and reconcile the state before continuing.

## Recovery
Do not create synthetic Work calls solely to probe quota.

While fallback is active, each new execution packet that independently justifies Work may make at most one legitimate Work handoff attempt. Never retry Work for the same `PACKET ID` solely to check availability.

- If that Work handoff succeeds, record recovery evidence and switch to NORMAL.
- If it again fails with qualifying quota/capacity/unavailability evidence, remain in fallback.

Sol decides whether a new packet genuinely meets the existing Work-justification rules; fallback status alone is not a reason to probe Work.

## Fallback execution packet
Use `templates/CLAUDE_FALLBACK_EXECUTION_PACKET.md`. Every packet includes:
- `PACKET ID` and `PACKET AUTHOR`;
- `EXECUTION MODE: CLAUDE_PRIMARY_FALLBACK` and mode-state reference;
- project/milestone and exact base SHA;
- applying-tool target branch;
- files/actions in scope;
- design/review reference when required;
- intended change and acceptance criteria;
- deterministic checks/tests;
- `DATA TOUCHED` and execution class;
- prohibited actions;
- required output format;
- stopping condition.

Claude may surface a blocker or unsafe instruction, but it may not silently redesign or expand scope.

## Read-only Claude bridge and authorship fidelity
This standard does not activate a writable Claude worker.

- Claude authors a unified diff, exact replacement content, commands, tests, or other inspectable implementation artifact.
- Sol/direct repository tools apply only the Claude-authored changes within the packet scope.
- Record the Claude run/artifact reference and resulting applied commit SHA.
- Compare the applied changed-file set and resulting diff/content with Claude's authored artifact.
- If Sol/direct tools make a substantive change not present in Claude's artifact, record the deviation and treat actual authorship accordingly rather than claiming Claude-only authorship.
- If available tools cannot perform the task, queue it for restored Work or require a clearly identified user/local action; do not widen permissions silently.

Fallback packets may not authorize edits to `CLAUDE.md`, `governance/`, `.github/workflows/`, the execution-mode state issue, or files outside scope unless those changes separately follow the governing review/approval path.

## Pass accounting and normal fallback cycle
1. Sol defines or references reviewed architecture/scope and prepares the packet.
2. Claude reviews any new Sol-authored Material/Critical design judgment before implementation.
3. Claude authors the bounded implementation.
4. Direct tools apply it and verify authorship fidelity.
5. Deterministic checks run.
6. Sol reviews the Claude-authored Material/Critical implementation as Pass 1 of the implementation cycle.
7. Claude performs one finding-scoped corrective implementation when needed.
8. Sol performs Pass 2 delta verification only when required.
9. Product Owner makes the consequential gate decision.

Do not create broad Sol/Claude redesign ping-pong. Unresolved material disagreement escalates to an empirical test, INVESTIGATE, or Product Owner decision under `REVIEW_PROTOCOL.md`.

## Stop conditions
Claude stops and returns control when:
- the packet stopping condition is met;
- scope would materially expand;
- a permission/credential/security boundary change is required;
- a Product Owner gate is reached;
- required capability is unavailable;
- unauthorized sensitive data would be required;
- a destructive or external consequential action is requested; or
- the task would modify collaboration governance, Claude instructions, workflow permissions, or mode-state controls outside the separate governing path.

`CLAUDE.md` and the packet template should point here rather than define competing stop semantics.

## Telemetry
Significant fallback cycles record in their normal review record when available:
- mode transition reference;
- `PACKET ID`, task/milestone;
- Claude run/artifact reference;
- applied commit SHA and fidelity result;
- Sol review result;
- corrective implementation count;
- recovery result when Work returns.

## Non-goals
This standard does not create quota polling, background execution by itself, writable delegation, extra autonomous review passes, or any change to Product Owner authority/data-handling rules.
