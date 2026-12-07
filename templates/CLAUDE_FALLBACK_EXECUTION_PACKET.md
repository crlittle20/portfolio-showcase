# Claude Fallback Execution Packet

PACKET ID: <stable packet id>
PACKET AUTHOR: <Sol|Product Owner>
EXECUTION MODE: `CLAUDE_PRIMARY_FALLBACK`
MODE STATE REF: <Execution Mode State issue/comment reference>
PROJECT: <project>
MILESTONE: <milestone>
BASE SHA: <exact base commit>
APPLYING-TOOL TARGET BRANCH: <non-main branch>
DATA TOUCHED: <yes|no — classification>
EXECUTION CLASS: <Routine|Material|Critical>
DESIGN / REVIEW REF: <required when the packet relies on Material/Critical design judgment>
PREDECESSOR PACKET / PARTIAL WORK REF: <if applicable>

## Scope
- <exact files/actions>

## Intended change
- <behavior/implementation objective>

## Acceptance criteria
1. <observable condition>
2. <observable condition>

## Deterministic checks / tests
- <test/check>
- <test/check>

## Governing references
- `governance/WORK_FALLBACK_ROUTING.md`
- `governance/REVIEW_PROTOCOL.md`
- <project ADR / contract / data-handling control as needed>

## Prohibited actions
- no merge to `main`
- no Product Owner approval or risk acceptance
- no permission/credential widening
- no destructive/external consequential action
- no unrelated redesign or scope expansion
- no production/customer/employer-confidential data unless separately authorized
- no edits outside the files/actions listed in Scope
- no edits to `CLAUDE.md`, `governance/`, `.github/workflows/`, or the `Execution Mode State` issue unless the packet is itself a separately reviewed/approved governance task
- no self-modification of Claude instructions or collaboration controls

## Required output
- one inspectable implementation artifact: unified diff or exact replacement content that can be applied without substantive reinterpretation
- files touched
- deterministic tests/checks run and results
- blockers or assumptions discovered
- any Critical/High risk noticed, one line each
- exact stopping state
- artifact/run reference suitable for the applying tool to record

## Applying-tool fidelity check
The applying tool must:
1. apply only the authored changes within Scope;
2. record the Claude artifact/run reference and resulting commit SHA;
3. compare the applied changed-file set and resulting diff/content to the Claude-authored artifact;
4. stop and record a deviation if substantive content differs rather than preserving a false Claude-only authorship claim.

## Corrective-cycle limit
If this packet is a corrective implementation after independent review, it must identify the original review/finding IDs. The corrective implementation is authorship, not a new review pass. Review-pass accounting remains governed by `REVIEW_PROTOCOL.md` and `WORK_FALLBACK_ROUTING.md`.

## Stopping condition
Use the authoritative stop conditions in `governance/WORK_FALLBACK_ROUTING.md`. Stop when the acceptance criteria are implemented and testable or any governing stop condition is reached.