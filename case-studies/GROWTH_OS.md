# Case study: Growth OS (flagship sales operating system)

Growth OS is a sales system for a fictional craft brewery, Hollow Oak Brewing Co. Each figure below cites an entry in the [evidence index](../EVIDENCE.md) or a file in this repository.

## The problem

A brewery's sales team needs to find opportunities, turn them into buying relationships, grow existing accounts and learn which actions work:
- **reps** need useful next actions;
- **managers** need to see gaps and blockers;
- **leadership** needs an evidence-based view of where to invest effort.

The plan, a version 0.3 planning draft, establishes no company financial baseline, lost-revenue estimate or software return [E-GO-7].

## What exists

**A synthetic sales demonstration.** As its documentation records [E-GO-6]:
- the standalone page needs no account, key, installation, paid service or internet connection;
- changes live only in page memory, and Reset restores the fictional dataset;
- the assistant is deterministic, with no LLM, and its role perspectives are not a security boundary;
- around the base demo there are an optional street map on a public basemap, a salesperson cockpit, a connection kit, a loopback "connected app" for rep and manager workflows, and the [Territory Leads](TERRITORY_LEADS.md) layer.

The navigation in the screenshots below shows its nine views: Salesperson cockpit, Sales workspace, Territory map, Today, Area and pipeline, Account detail, Team results, Email connections and Ordering setup. The data is fictional throughout.

| | |
|---|---|
| ![Today view](../screenshots/growth-os-today.jpg) | ![Salesperson cockpit](../screenshots/growth-os-salesperson-cockpit.jpg) |

![Team results](../screenshots/growth-os-team-results.jpg)

*All three views show fictional accounts, people and figures.*

**A native Dataverse foundation for the first working release.**
- 17 custom tables, 259 fields, 48 lookups and 9 alternate keys, created in the owner's own Microsoft development environment on 2026-10-07 [E-GO-1].
- A command layer on top of them: seven Custom API entry points, a policy resolver, a write guard and a developer tool [E-GO-2].
- The author's build checks: 67 primitive checks, 48 plugin-layer checks, 9 contract checks and 25 developer-tool admission checks, and 32 of 32 deliberately planted mutations caught [E-GO-2].
- Independent review of the command layer (RV-GO-002) ended with no unresolved blockers within its authorised scope [E-GO-3]. The review of the plan and foundation (RV-GO-001) recorded blockers remaining at its Pass 12, on 2026-10-07 [E-GO-4]. The Product Owner approved merging the build into the Growth OS development branch, not into the main line [E-GO-5].

**Tests.** A committed transcript gives Node: 386 of 386 passing, and Python: 345 run, with three standing failures (two failures and one error) [E-TL-3].

## How it was built

- **A phased master plan,** from scope and a synthetic demonstration, through a first release and a pilot connected to real sources, to account growth, team coaching and adaptive capabilities [E-GO-7].
- **Who built what.** Planning and the native foundation came from ChatGPT (the architect) and Codex. Claude wrote the native command layer and Territory Leads. Independent reviews covered the plan and the foundation (RV-GO-001), the command layer (RV-GO-002) and Territory Leads (Codex).
- **Stack.** The demo is vanilla JavaScript, tested with Node, plus Python's standard library, SQLite and MapLibre. The native layer is C# Dataverse plugins and a .NET developer tool, on Dataverse Custom APIs.

## Limits, stated plainly

- **The first working release is not built.** As of the build record of 2026-10-08, the Power Apps screens for the first journey were not built, and app, flow, report and agent behaviour was listed as not proven [E-GO-2].
- **As of 2026-10-07, all 49 findings in the gate register were open** (9 High, 32 Medium, 8 Low); only independent review can close them [E-GO-4]. That is why no Growth OS code is published here yet.

## My role

I set the plan's working defaults. When the open planning choices came up, I adopted the recommended answers: a first pilot of one territory, two reps and one manager over six weeks, with a deal counted as won only on a verified qualifying order [E-GO-7]. I approved merging the native command layer into the Growth OS development branch, and not into the main line [E-GO-5]. I chose not to accept the nine open High findings [E-GO-4] in order to publish the code, so Growth OS appears here as a case study and screenshots [E-PF-3].
