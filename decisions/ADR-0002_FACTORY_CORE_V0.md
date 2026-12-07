# ADR-0002 — Define Factory Core v0 as Contracts and Standards

- Status: Accepted
- Date: 2026-10-02
- Project: Portfolio Factory
- Scope level: MVP
- Author: ChatGPT
- Decider: Product Owner
- Approval date: 2026-10-02
- Related review ID: RV-001, RV-002
- Supersedes: —
- Superseded by: —

## Context
The initial architecture listed many possible Factory Core components before a real project existed to prove their interfaces.

## Options Considered
### Option A — Build all shared components before the pilot
Pros: centralization from day one.
Cons: high risk of speculative abstractions.

### Option B — Build no Core until after Incident Tracker
Pros: zero speculative implementation.
Cons: loses useful consistency in contracts/testing/evidence.

### Option C — Contracts-first Core, harvest implementations from Incident Tracker
Pros: establishes consistent schemas/conventions while letting real usage drive reusable software.
Cons: some patterns may change after the pilot.

## Decision
Choose Option C.

Factory Core v0 contains platform-agnostic contracts and standards only:
- audit/event schema
- status/workflow conventions
- exception/error schema
- test-evidence convention
- evidence/review conventions

Incident Tracker is the first project used to discover and extract reusable implementation components.

## Rationale
This preserves the walking-skeleton principle and avoids overengineering while still giving the pilot stable conventions.

## Consequences
Factory Core implementation work is deliberately limited before Incident Tracker. Platform selection belongs in project ADRs.

## Validation
The Incident Tracker can consume the contracts without requiring speculative shared software.

## Revisit Trigger
Two or more projects demonstrate the same implementation pattern and extraction would reduce duplication.
