# ADR-0003 — Factory Core conventions and direct approval gates

- Status: Accepted
- Date: 2026-10-03
- Project: Factory Core
- Scope level: MVP
- Author: ChatGPT
- Decider: Product Owner
- Approval date: 2026-10-03
- Approval record: reviews/RV-011_FACTORY_CORE_BASELINE_APPROVAL.md
- Related review IDs: RV-003 through RV-009
- Supersedes: None (clarifies ADR-0002 without replacing it)

## Context and options
Claude found ambiguous gates, identity, histories and evidence conventions in the initial draft. Leaving semantics to each project risks drift; adding a shared runtime before pilot evidence is speculative. The selected proposal defines logical conventions and manual validation, with no platform/runtime implementation.

## Accepted decision
Use shared closed-enum/metadata conventions, UTC timestamps, explicit IDs/versions/references, retained workflow initialization and ordered transitions, append-only test executions, and revisioned evidence/review snapshots.

Restore direct Product Owner control of consequential decisions. Models propose changes and obtain independent reviews; they do not approve gates or accept material risk. Critical findings block merge and release until verified resolution and cannot be risk-accepted. High findings may be accepted only by a direct, finding-specific Product Owner decision. A Critical allegation may be rejected only with independent evidence that the risk is absent and direct Product Owner sign-off; rejection cannot disguise acceptance of an existing risk.

The repository DoD is tightened to remove its older blanket Critical/High acceptance exception, bringing all current gates into agreement with the strict Critical rule. Material test evidence retains the proposed must-level requirements.

## Explicit change record: delegated proposal withdrawn
Earlier unapproved revisions of this ADR proposed reusable model delegation and made Critical risks eligible for acceptance. Those proposals are withdrawn following the Product Owner's current instruction: restore protocol permissions, fix Critical-risk acceptance, then obtain independent verification. The earlier draft is retained in Git history, and original reviewer responses remain unaltered. RISK-001's historical one-hour acceptance supplies no current authority; RISK-002/RISK-003 were never finalized.

The additional verification is expressly user-requested after escalation and is limited to one extra pass for this correction, not an autonomous reset of the normal two-pass cap. RV-009 records its authorization. It grants no baseline approval or merge permission.

## Consequences and validation
Common records remain more precise but require pilot validation. No executable schema, CI, shared library or platform component is introduced. Contract examples and targeted gate checks must pass, followed by independent verification of the revised commit. Final baseline/governance approval and merge remain with the Product Owner. Revisit conventions based on real Incident Tracker evidence; implementation extraction still requires demonstrated reuse.
