# Test Evidence Standard

- Version: 0.2
- Status: Approved
- Owner: Product Owner
- Last reviewed: 2026-10-03

Each material test execution must record:
- Stable Test Case ID and a new run ID for each execution
- Project / version / commit
- Requirement or rule under test
- Synthetic dataset or fixture used, or an explicit no-dataset rationale
- Preconditions
- Steps
- Expected result
- Actual result
- Pass / Fail / Blocked
- Evidence location (screenshot, run log, output file)
- Tester
- Date
- Defect/issue ID if failed

For workflows and low-code apps, a single successful manual run is not sufficient. Cover the happy path plus material boundary/error cases appropriate to the risk.

## Materiality and logical representation
A test is material when it supports a core workflow, important business rule, material boundary/error path, security/data-integrity claim, acceptance criterion or release gate. The author cannot mark such a test nonmaterial merely to omit evidence. Failed material tests require a defect/issue reference; blocked tests explain the blocker. Keep prior executions, including failures.

[Factory Core Test Evidence](../factory-core/contracts/TEST_EVIDENCE_CONTRACT.md) supplies the logical field names and conditional validation rules for Core consumers. Manual/automated is an execution method, not a new Core test category. Match actual to expected by review, not by a pass label alone. A contracts-only milestone uses documented example checks and a paper mapping; it must not claim a runtime test was executed.

The strengthening proposed in ADR-0003 / RV-004 was directly approved by the Product Owner in RV-011 before merge.
