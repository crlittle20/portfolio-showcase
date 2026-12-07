# Portfolio Factory

An AI-assisted engineering system for building, testing, documenting and reviewing business systems. AI models write and review the work; the Product Owner makes the approvals and consequential decisions.

This repository is a curated public view of a private development repository. It holds the case studies, the governance system the work runs under, and an [evidence index](EVIDENCE.md). Each figure on this page and in the case studies cites an index entry or a file included in this repository, and each index entry names a dated record in the development repository and says whether its result is the author's own check or an independent review.

## Projects

| Project | What it is | Status | Read more |
|---|---|---|---|
| **Growth OS: Territory Leads** | A state's public alcohol-licence data, turned into a lead layer a sales rep can trust inside a territory map | Built; independently reviewed [E-TL-1, E-TL-2]; rehearsed on real data in two municipalities [E-TL-5]; statewide designs parked [E-TL-6] | [Case study](case-studies/TERRITORY_LEADS.md) |
| **Growth OS** | Flagship sales operating system: the next useful move, field capture, territory map and team results | Synthetic demonstration built [E-GO-6]; Dataverse foundation built in a development environment [E-GO-1], with review findings open as of 2026-10-07 [E-GO-4]; the first working release was not built as of 2026-10-08 [E-GO-2] | [Case study](case-studies/GROWTH_OS.md) |
| **Incident Tracker** | A governed incident lifecycle on the Microsoft Power Platform | Architecture approved [E-IT-1]; dependency spike: 6 checks passed, 2 with limitations, 2 paused [E-IT-2]; offline reference model built, its corrections awaiting review [E-IT-3, E-IT-4] | [Case study](case-studies/INCIDENT_TRACKER.md) |
| **Portfolio Factory** | The governance, review and evidence system all of these run under | Foundation ADRs accepted and Factory Core 0.2.0 baseline approved [E-PF-1, E-PF-2]; several governance documents still drafts or proposals | [Case study](case-studies/PORTFOLIO_FACTORY.md) |
| **CareerOS** *(separate repository)* | A separate project | Not covered here | [Link](case-studies/CAREEROS.md) |

![Growth OS: the Today view, on fictional data](screenshots/growth-os-today.jpg)

## How the work is done

- **Roles.** The Product Owner sets priorities and makes the approvals and consequential decisions. AI models write the work and review it; by rule, the author of a change is not its own independent reviewer.
- **Independent review, and the author's own checks, kept apart.** Territory Leads was reviewed independently by Codex, and the Growth OS command layer by a different model. The author's own checks, such as regression tests and mutation checks, are listed separately in the evidence index.
- **Decisions in writing.** Material architecture changes go through an ADR ([`decisions/`](decisions/)) or a project decision record before they are built.
- **Data handling.** Demonstrations use synthetic data. Files holding real records are kept outside the repository.

## What this repository contains

- [`case-studies/`](case-studies/): one case study per project
- [`EVIDENCE.md`](EVIDENCE.md): the evidence index, and the status of each copied file
- [`governance/`](governance/): charter, architecture, review protocol, data handling, test evidence, definition of done, WIP policy, fallback routing
- [`decisions/`](decisions/): the foundation's Architecture Decision Records
- [`factory-core/`](factory-core/): the shared contracts and conventions every project maps to
- [`templates/`](templates/): templates for ADRs, project manifests, review records and execution packets
- [`projects/incident-tracker/`](projects/incident-tracker/): Incident Tracker's architecture documents
- [`screenshots/`](screenshots/): views of the fictional Growth OS demo

The governance, decision, Factory Core, template and Incident Tracker files are copied from the development repository's main line, as of 2026-10-03. Each keeps its own status line: some are approved, others are still drafts or proposals. [Status of the copied files](EVIDENCE.md#status-of-the-copied-files) lists which is which and the decision behind each approval. For publication, private links were made plain text, references to private accounts, issues and sessions were made generic, and a few private references were removed.

## What is not here yet

Code is published only where no open High finding applies:
- Growth OS had 9 open High findings in its gate register as of 2026-10-07 [E-GO-4].
- Incident Tracker's offline model has corrections awaiting independent review [E-IT-4].
- Territory Leads' code will follow after a review of its test data for publication.
