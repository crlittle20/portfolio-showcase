# ADR-0005 — Restricted routine-decision delegation

- Status: Accepted policy design
- Approval record: RV-015
- Date: 2026-10-03
- Owner / final decider: Product Owner
- Related: ADR-0003, REVIEW_PROTOCOL 0.4, RV-009, RV-012, RV-013
- Policy approval: granted 2026-10-03; operational activation: BLOCKED; no grant active

## Context
The user requests a future absence mode with a log and agreement from both Codex and Claude before any decision on their behalf. The user explicitly separated this from work handoffs. Earlier delegation was revoked and must not silently return. Claude's initial review of the policy change found High B1 (policy ambiguity) and B2 (shared posting identity).

## Proposed decision and explicit change record
Introduce a closed allowlist for Low, reversible internal choices: D1 equivalent draft presentation, D2 Low polish deferral without gate clearance, D3 ordering existing tasks without priority/scope change. Amend Review Protocol from 0.4 to proposed 0.5 to distinguish such operational choices from reserved approvals. This clarification adds no exception to the prohibition on model gate approvals or material risk acceptance. All risk acceptance remains a direct Product Owner decision under ReviewRecord.

ADR-0003 and RV-009 remain historical/current authority for direct gate decisions; their withdrawn broad delegation stays withdrawn. No contract fields are added and ReviewRecord's no-delegation rule remains intact. A separate operational decision ledger is used; never encode a delegated operational choice as product_owner_approval.

The new policy can be approved as a design while remaining operationally disabled. Activation needs independently tested human/model identity separation, private independent assessments, candidate binding, revocation and atomic decision reservation, then direct Product Owner activation approval and a fresh explicit grant. These controls are not present in the current shared-account connector. Policy approval/merge alone cannot activate the mechanism.

## Alternatives and tradeoffs
Broad delegation would be convenient but conflicts with strict human gates. Permanent prohibition on all routine delegation avoids new controls but does not address the user's request. Select a limited, dormant design with explicit implementation prerequisites. This costs more setup and may hold decisions when one assistant is unavailable; ordinary authorized work is unaffected.

## Verification and next decision
Use RV-013's boundary scenarios and Claude's remaining independent verification pass. Keep B1/B2 open pending verification; neither is risk-accepted. The Product Owner alone decides whether to approve/merge the proposed policy. A later implementation must test its controls before seeking activation; no repository token or workflow changes are made here.
