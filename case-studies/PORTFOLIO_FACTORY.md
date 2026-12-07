# Case study: Portfolio Factory (the system behind the work)

The rules and decisions this case study describes are in this repository: [`governance/`](../governance/), [`decisions/`](../decisions/), [`factory-core/`](../factory-core/) and [`templates/`](../templates/), copied from the development repository's main line. Some are approved; others are still drafts or proposals. [Status of the copied files](../EVIDENCE.md#status-of-the-copied-files) shows which, and the decision behind each approval.

## The idea

AI models can write and review a lot of code quickly. What they can't do on their own is make the work trustworthy. Portfolio Factory is a governed delivery system that puts controls around that speed:
- requirements and architecture first;
- a bounded, independent AI review;
- deterministic tests;
- a Product Owner gate on every consequential step.

## How it works

- **Separate roles** ([`SYSTEM_CHARTER.md`](../governance/SYSTEM_CHARTER.md), a draft):
  - The **Product Owner** sets priorities and makes the approvals and consequential decisions.
  - **ChatGPT** ("Sol") is the architect and orchestrator.
  - **Claude** is the independent reviewer and challenger. Claude also writes bounded implementations, which a different model reviews: Sol under the fallback standard ([`WORK_FALLBACK_ROUTING.md`](../governance/WORK_FALLBACK_ROUTING.md), a proposal), or Codex where the owner assigned it.
  - **Codex** handles work handoff ([ADR-0004](../decisions/ADR-0004_AGENT_WORK_HANDOFF.md), accepted for a read-only pilot). It has also built and reviewed work; it was the independent reviewer of Territory Leads.
  - **By rule, the author of a change is not its own independent reviewer.**
- **Written rules** in [`governance/`](../governance/). The definition of done and the test-evidence standard are approved. The charter, architecture, data handling and WIP policy are drafts. The review protocol's version here (0.8), fallback routing and AI collaboration efficiency are proposals. The approval-delegation policy is an approved design whose activation is blocked.
- **Decisions before building.** Five accepted ADRs set the foundation:
  1. the governance model;
  2. Factory Core as contracts and standards;
  3. its conventions and direct approval gates;
  4. usage-driven work handoff;
  5. restricted delegation of routine decisions.

  Each project keeps its own decision records too. Territory Leads' decision record reached revision 30 [E-TL-7].
- **Bounded review** ([`REVIEW_PROTOCOL.md`](../governance/REVIEW_PROTOCOL.md), version 0.8, a proposal; the approved version is 0.5 [E-PF-1]): Pass 1, then a Pass 2 that checks only what changed. Any extra pass needs the owner's explicit instruction. A model's verdict is advice, never approval.
- **Evidence.** [`TEST_EVIDENCE_STANDARD.md`](../governance/TEST_EVIDENCE_STANDARD.md) sets what each material test run records: the case, version, data, expected and actual result, and where the evidence is kept. On Territory Leads and the Growth OS native layer the author also added its own checks: regression tests and mutation checks in Territory Leads' code-fix rounds [E-TL-8], and 32 of 32 planted mutations caught on the native layer [E-GO-2]. These are the author's checks, not independent review.
- **Data handling** ([`DATA_HANDLING.md`](../governance/DATA_HANDLING.md), a draft): demonstrations use synthetic data, employer-confidential material is prohibited, and a privacy review comes before any public release. This repository is a curated export for that reason.

## What it produced

- Accepted foundation ADRs and an approved Factory Core 0.2.0 baseline [E-PF-1, E-PF-2].
- Incident Tracker's approved architecture [E-IT-1], a dependency spike [E-IT-2], and an offline model whose latest corrections await review [E-IT-4].
- Growth OS's demonstration [E-GO-6] and native foundation [E-GO-1], with review findings open as of 2026-10-07 [E-GO-4].
- Territory Leads, independently reviewed [E-TL-1, E-TL-2] and rehearsed on real data [E-TL-5].

See the other case studies.

## What it costs, honestly

Work moves slower per change. On Territory Leads, review ran in rounds: Codex Review 21 found nothing left to fix in the code and runbook [E-TL-1], and later reviews of the statewide design still found gaps that also applied to the existing code [E-TL-2]. Two statewide designs were parked with Critical or High findings still open [E-TL-6], which also shows the limit of the method: a design that keeps growing under review is better stopped than patched round after round.

In exchange, the figures in this portfolio come from recorded tests, receipts and reviews listed in the [evidence index](../EVIDENCE.md), or from files included here, and each index entry says whether a result is the author's own or an independent review's.

## My role

The models write and review; I make the approvals and the consequential calls. I approved the Factory Core 0.2.0 baseline and its governance changes, then version 0.5 of the review protocol and the design of the delegation policy [E-PF-1]. On the Factory Core change I had the rule allowing Critical findings to be risk-accepted removed, then asked for one more independent verification pass ([`REVIEW_PROTOCOL.md`](../governance/REVIEW_PROTOCOL.md), [ADR-0003](../decisions/ADR-0003_FACTORY_CORE_CONVENTIONS.md)). I revoked an earlier delegation of my decisions, and its replacement stays blocked until an approval can be proven to be mine ([ADR-0005](../decisions/ADR-0005_ROUTINE_DECISION_DELEGATION.md), [`TEMPORARY_APPROVAL_DELEGATION.md`](../governance/TEMPORARY_APPROVAL_DELEGATION.md)). I chose what this public repository shows, and its publication stays my own separate decision [E-PF-3].
