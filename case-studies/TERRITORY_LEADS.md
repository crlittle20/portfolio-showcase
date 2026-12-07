# Case study: Territory Leads (a layer in Growth OS)

Each figure and design claim below cites an entry in the [evidence index](../EVIDENCE.md). Those entries point to dated records in the private development repository.

## The problem

A field sales rep wants to know which businesses in their chosen area have **just received** an alcohol licence (a new account to visit) and which have **applied** for one (an opening to watch). The state's licensing regulator publishes both as open data. The data is public, but using it well is not simple:
- it changes while you read it;
- it has no snapshot or version you can pin;
- a sales tool built on it must not become a CRM, assign territory or send outreach by accident.

## What was built

A panel and pin layer inside the Growth OS Territory Map, backed by an offline index that can be verified. The design below is from the decision record, the operations runbook and the panel's code at the same revision [E-TL-7]:

- **Named inputs.** A build accepts exactly one input bundle, identified by its SHA-256. A capture covers one to eight named cities. It reads them, then reads them all again, and writes the bundle only if both reads match. The result is labelled honestly: "bounded captured read, not an atomic publication".
- **A local SQLite index,** built in resumable per-city partitions, with count verification. Every partition is cut from the same stored bundle, so one build never mixes captures.
- **Atomic promotion.**
  - Snapshots are read-only and named by their content. A `CURRENT.json` pointer switches to a new one in one step.
  - Read-only commands answer an operator's questions: `outcome` (did my promotion commit?), `lock-status`, and `capacity` (with hash verification).
  - A separate command, `recover-lock`, moves a stale lock aside and records the move. It runs only with the lock's id confirmed and only when the runbook's checks allow.
- **A history that does not overstate.** A pending application that disappears from the feed is shown as "Not seen in the latest read", never as "approved". A build or promotion that would mix synthetic and real data in one history is refused.
- **A loopback preview API.** Every page names the snapshot it came from. A request for a different snapshot is refused (HTTP 409), so pages from two versions are never mixed.
- **Guardrails.**
  - Issued licences are shown for reference; pending applications go on a watch list, never on the map.
  - Leads are display-only: no CRM record, assignment, export or outreach.
  - An issued licence gets a map pin only from a reviewed US Census street-range receipt, and the pin is labelled approximate.
  - Files holding real records are kept outside the repository.

## How it was checked

- **Independent review.** Claude wrote the code, and Codex reviewed it.
  - Codex Review 21 found no remaining finding in the code, the browser and preview assets, the tests and the runbook [E-TL-1].
  - Reviews 22 to 28 were of the statewide design. Findings of Reviews 23 to 27 also applied to the existing code's data lineage and verification, and were corrected in the decision record and the code. Review 28 confirmed that Review 27's findings were closed, and found no new Critical issue and no new High issue in production code. Review 29 found no new Critical or High issue in the changed lines, including the test corrections that followed [E-TL-2].
- **The author's own checks,** which are not independent review. The author's fixes ledgers for the operations reviews record regression tests and mutation checks in each round that changed code [E-TL-8]. The test counts below are the ones the records give.
  - A committed transcript at the final revision, whose code is unchanged since the revision Review 29 checked: the Growth OS Node suite passes 386 of 386; the broader Python validation run has three standing failures, none of them in Territory Leads [E-TL-3].
  - The review ledger of an earlier revision gives 217 tests for the Territory Leads Python suite, 8 of them HTTP tests on a loopback server. No transcript of that run was committed [E-TL-4].
- **A real-data rehearsal.** In a bounded rehearsal on the owner's instruction, the real commands promoted a staging file, built earlier from a bounded captured read of public licensing data for two municipalities, into a folder of its own. The promotion committed with no warnings, and the operator checks, the preview API and the panel were all clean [E-TL-5].

## What it shows

- Turning messy public data into something a salesperson can trust, without claiming more than the source supports.
- Designing for failure: interrupted promotions, stale locks, partial files, lost pointers and mixed history each have a defined outcome in the decision record or the runbook [E-TL-7].
- Working inside governance: a decision record, an operations runbook, independent review, and the owner's decisions on the rehearsal and on parking the statewide designs. No statewide run has taken place [E-TL-6], and the leads are display-only, with no outreach [E-TL-7].

## Limits, stated plainly

- It works on one to eight named cities. Statewide capture is not built. Two statewide designs were drafted and then parked by the owner, with Critical or High review findings still open [E-TL-6].
- The tools assume a single writer: only promotion writes the live pointer. The preview server listens on the loopback address only [E-TL-7].
- The code is not in this repository yet. It will follow after a review of its test data for publication.

## My role

I asked for Territory Leads: a lead layer inside the existing Territory Map, built on a public licensing-data pilot I supplied. I set its first rule: synthetic or bounded inputs only, until independent review [E-TL-7]. Codex did the reviews; I directed each round and decided what happened to its findings. After Review 21 found nothing left to fix, I had the two-municipality rehearsal promoted [E-TL-5]. When reviews of the statewide designs kept finding new High issues, I parked both rather than build them [E-TL-6].
