# Factory Core Contract — Portfolio Evidence

- Contract: PortfolioEvidenceRecord
- Version: 0.2.0
- Status: Approved
- Owner: Product Owner

## Purpose
Standardize evidence that demonstrates what a project does, how it was tested, and what professional capability it proves.

## Consumers and common rules
Portfolio authors, privacy reviewers and intended artifact audiences.

[Common conventions](../COMMON_CONVENTIONS.md) apply, including required `contract_version`, optional `metadata`, closed enums, identity, timestamps, references and safety. [Mapping template](../MAPPING_TEMPLATE.md) records project mappings.

## Required fields
| Field | Type / format | Meaning |
|---|---|---|
| `evidence_id` | string | Stable logical evidence ID; unique snapshot key includes revision |
| `revision` | integer >= 1 | Snapshot revision under common conventions |
| `project_id` | string | Project the artifact belongs to |
| `project_version` | string | Version/milestone demonstrated |
| `evidence_type` | enum | `screenshot`, `diagram`, `log`, `test_result`, `metric`, `demo`, `document`, `before_after` |
| `captured_at` | RFC 3339 UTC timestamp | When evidence was captured |
| `title` | string | Short evidence title |
| `claim` | string | What the artifact demonstrates |
| `artifact_ref` | string | Repository path or stable reference |

## Optional fields
| Field | Type / format | Meaning |
|---|---|---|
| `requirement_ref` | string | Requirement/acceptance criterion supported |
| `test_case_ref` | canonical test-run reference | Exact execution; required for test_result |
| `previous_revision_ref` | canonical snapshot reference | Required at revision > 1; points to preceding revision |
| `artifact_commit_sha` | full SHA | Snapshot holding a repo-relative artifact |
| `privacy_review_ref` | reference | Recorded privacy check with reviewer, timestamp and decision; required for portfolio/public audience |
| `personal_disclosure_approval_ref` | reference | Product Owner approval when intentionally disclosing Personal data |
| `commit_sha` | full SHA | Required source revision represented, when the claim asserts software behavior, test outcome, log output or a computed metric from source-controlled code; source-independent documents/diagrams may omit it with notes explaining why |
| `kpi_ref` | string | Metric/KPI definition supported |
| `audience` | enum | `internal`, `portfolio`, `public` |
| `redaction_status` | enum | `not_required`, `redacted`, `review_required` |
| `notes` | string | Safe explanatory context |

## Validation rules
- Evidence must support a specific, inspectable claim rather than vague statements.
- Public/portfolio evidence requires redaction_status = not_required or redacted and privacy_review_ref. review_required or an omitted redaction status blocks release. Personal disclosure additionally requires personal_disclosure_approval_ref; omission cannot imply approval.
- `artifact_ref` must point to an artifact that exists or to a deliberately externalized stable reference.
- test_result is a pointer to a TestEvidenceRecord, not a competing execution result. It requires test_case_ref with test_case_id and run_id and an artifact_ref pointing to the serialized execution record (for example a JSON file or a Markdown execution section) at an immutable artifact revision. test_case_ref identifies the logical execution; artifact_ref identifies where its record can be inspected. Other test-derived evidence must also link its execution.
- Screenshots/logs must be reviewed for secrets, employer-confidential material, personal identifiers, and production/customer data before portfolio/public use.
- Evidence should be captured during the build, not reconstructed from memory at the end.

## Semantics and history
Evidence types: screenshot = captured UI; diagram = structural/process visual; log = recorded events; test_result = exact test execution; metric = measured value with a KPI definition; demo = repeatable demonstration; document = written artifact; before_after = paired observations with comparable context. A metric requires kpi_ref; before_after requires notes identifying both observations and their comparison basis.

Audience: internal = project review (default if omitted); portfolio = selected professional sharing; public = unrestricted publication. Redaction: not_required = reviewed with nothing to remove; redacted = sanitized artifact reviewed; review_required = not cleared. Internal does not bypass data-handling rules.

Evidence metadata is versioned; corrections retain prior revisions and artifact references. A replaced artifact gets a new immutable reference. Approval applies only to the artifact revision actually reviewed.

## Extension rules
Use metadata.project_subtype for local evidence types; retain a valid Core evidence_type on every record.

## Valid synthetic example
```json
{
  "contract_version": "0.2.0",
  "evidence_id": "EVID-IT-014",
  "revision": 1,
  "project_id": "incident-tracker",
  "project_version": "0.1.0",
  "evidence_type": "screenshot",
  "captured_at": "2026-10-02T22:30:00Z",
  "title": "Blocked-state validation",
  "claim": "The incident form prevents a blocked status from being saved without a reason code.",
  "artifact_ref": "evidence/incident-tracker/tests/IT-WF-007.png",
  "artifact_commit_sha": "1111111111111111111111111111111111111111",
  "commit_sha": "1111111111111111111111111111111111111111",
  "test_case_ref": "test-run:incident-tracker/IT-WF-007#run-007-001",
  "privacy_review_ref": "privacy-review:incident-tracker/PRIV-001",
  "audience": "portfolio",
  "redaction_status": "not_required"
}
```

## Invalid / boundary example
Invalid because the claim is vague and the artifact reference points to an unspecified local desktop location.

```json
{
  "contract_version": "0.2.0",
  "evidence_id": "EVID-IT-015",
  "revision": 1,
  "project_id": "incident-tracker",
  "project_version": "0.1.0",
  "evidence_type": "screenshot",
  "captured_at": "2026-10-02T22:31:00Z",
  "title": "App works",
  "claim": "Looks good.",
  "artifact_ref": "<local desktop path>/picture.png"
}
```
