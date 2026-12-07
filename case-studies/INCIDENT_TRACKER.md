# Case study: Incident Tracker (engineering in progress)

Incident Tracker is presented as work in progress: no platform component has been built yet. Its architecture documents are in this repository under [`projects/incident-tracker/`](../projects/incident-tracker/). Their status lines still read "candidate", as written before the owner's approval; the approval itself is recorded in the development repository [E-IT-1]. Other figures cite the [evidence index](../EVIDENCE.md).

## The problem

Operations teams need to capture incidents, control their lifecycle, track service levels, see exceptions and reconstruct what happened. Incident Tracker is also the factory's **first pilot**. It is meant to prove the Factory Core contracts end to end ([`PROJECT_MANIFEST.md`](../projects/incident-tracker/PROJECT_MANIFEST.md)), and that proof waits for the walking skeleton.

**MVP scope:** one synthetic, end-to-end walking skeleton on the Microsoft Power Platform (Power Apps, Dataverse, Power Automate and Power BI Desktop). Integrations, AI and production readiness are explicit non-goals.

## The design

All of this is in [`ARCHITECTURE.md`](../projects/incident-tracker/ARCHITECTURE.md) and [`PROJECT_MANIFEST.md`](../projects/incident-tracker/PROJECT_MANIFEST.md):
- **Command flow:** a Canvas app sends commands, Power Automate flows do the work, Dataverse holds the records, and a Power BI "Operations Command Center" reports on them.
- **The records:** `IncidentTransition` is the authoritative, append-only history; `Incident` is a projection of it; every change also writes an `AuditEvent`; `ExceptionRecord` captures failures; `SlaPolicy` holds the targets.
- **The lifecycle:** a fixed set of states and allowed transitions. Closed and cancelled are final, and "blocked" needs a reason.
- **Service levels:** acknowledge and resolve targets for P1 to P4. A breach flag is historical and set once.
- **Fail closed:** the sequence number comes from the history; exactly one matching audit event is required; no multi-row atomicity is claimed; there is no automatic repair.
- **Least privilege** for operators. Where the platform cannot enforce it, the claim narrows to "drift detected" rather than overstate.

## What has been done

- **The architecture was reviewed and approved.** Claude reviewed it and the architect reconciled the findings (RV-IT-001). Pass 1 found 9 Medium and 2 Low findings, and Pass 2 found no unresolved blockers. The Product Owner approved the final revision on 2026-10-03 [E-IT-1].
- **A dependency spike against a real development environment:** 6 checks passed, 2 passed with limitations, and 2 are set up but paused at the operator account's MFA registration [E-IT-2].
- **An offline reference model:** a schema and state machine, service-level policies, flow and Canvas specifications, DAX drafts, material test cases, a lifecycle oracle and generated fixtures. The author reports 45 tests passing in the corrected version, which has not yet been independently reviewed [E-IT-3].
- **An independent review of the offline preparation** (RV-IT-002) found one High, two Medium and one Low finding. The corrections are written and are waiting for their own independent review [E-IT-4]. That is why the offline model's code is not published here yet.

## What it shows

- Designing for auditability first: the history is the truth, and the screen state is derived from it.
- Testing the platform before building on it, and narrowing claims where the platform can't guarantee them.
- The same governance as every project here: written decisions, independent review and owner gates.

## Limits, stated plainly

- No platform component is built, and the DAX has not been run.
- The development environment has its own usage and retention limits, which a later build must plan for.

## Next

1. The operator account's MFA registration, so the two paused checks can run.
2. Independent review of the corrections.
3. The walking skeleton, then end-to-end evidence, review and user acceptance.

## My role

I approved the architecture on 2026-10-03, after Claude's review and the architect's reconciliation [E-IT-1]. In the dependency spike I made the platform calls: Power BI Desktop for the first release's analytics, with the online service left for later, and the approach to source control. I created the non-admin operator account; Claude built the least-privilege role and the test app it uses. The last two checks wait on that account's MFA registration, which I deferred and still have to complete [E-IT-2].
