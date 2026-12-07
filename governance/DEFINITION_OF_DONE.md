# Definition of Done

- Version: 0.3
- Status: Approved
- Owner: Product Owner
- Last reviewed: 2026-10-03

A project or milestone is complete only when the requirements appropriate to its scope are satisfied.

## Governance / Foundation milestone
- Required governance artifacts exist
- Material decisions are recorded in ADRs
- Independent review record is stored
- No unresolved Critical finding remains; Critical risk acceptance cannot clear the gate
- No unresolved High finding remains without direct, explicit Product Owner risk acceptance
- Direct Product Owner sign-off on the exact reviewed revision is recorded; models cannot approve or accept material risk
- Known limitations and deferred improvements are documented

## Project / MVP required
- End-to-end workflow works
- Data model is documented
- Key failure paths are handled
- Important business rules are explicit
- Tests cover core happy paths and material edge cases
- Test evidence follows `governance/TEST_EVIDENCE_STANDARD.md`
- No secrets or unauthorized/confidential data are present
- Data classification is recorded
- Material architecture decisions are recorded
- No unresolved Critical finding remains; Critical risk acceptance cannot clear the gate
- No unresolved High finding remains without direct, explicit Product Owner risk acceptance
- KPIs have defined formulas and sources where applicable
- Evidence/screenshots are captured
- README or case-study documentation explains the system
- Known limitations are documented
- Deferred improvements are in the Upgrade Registry
- User acceptance is complete

## Portfolio+ additions
- Stronger analytics
- Regression coverage
- Auditability/observability
- Reusable components extracted where justified
- Demo script
- Resume bullets / STAR story / LinkedIn-ready evidence
- Independent review complete with no unresolved material finding

## Not sufficient by itself
- App opens
- Flow ran once
- Dashboard looks polished
- AI produced a plausible response

## Current authority
Baseline/governance changes and merge/release require direct Product Owner approval under REVIEW_PROTOCOL. Historical delegated decisions are not current authorization. The Critical prohibition applies to every scope, including Portfolio+; its existing stricter no-unresolved-material-finding requirement remains unchanged.
