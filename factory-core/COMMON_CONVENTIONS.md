# Common conventions — Factory Core 0.2.0 (Approved)

These rules apply to every contract, field table and example. They define logical behavior, not a storage engine or runtime. [README versioning](README.md#contract-versioning-normative) is normative; governance controls approval and data safety.

## Required common field
Every top-level logical record requires `contract_version: "0.2.0"`. Required strings must be nonempty; required collections follow their contract cardinality. Optional means absent is allowed; null is not an alternate enum or missing-value marker.

## IDs and references
- `project_id` is a lowercase kebab slug matching the Project ID column in the Project Registry (pattern `^[a-z0-9]+(?:-[a-z0-9]+)*$`).
- IDs are case-sensitive, stable, nonempty strings without whitespace. Record IDs are unique within a project and record kind; qualified identity is (project_id, record kind, ID). Workflow IDs identify instances; entity IDs identify domain objects. Correlation IDs intentionally group multiple records.
- Finding IDs are unique within a review; test_case_id identifies a stable case and may repeat across runs. run_id is unique within a project; each run_id identifies one test-case execution.
- Suggested prefixes: evt-, wf-, tr-, err-, run-, EVID-, RV-. They are conventions, not validators. Repository review records use RV-001 style numbering; examples do not reserve real IDs.
- Git commit references, including reviewed_ref and commit_sha, use a full 40-character lowercase hexadecimal SHA. Branch names, tags, short SHAs and "latest" are not immutable review references.
- Artifact references are repository-relative forward-slash paths without traversal, or absolute HTTPS URIs to immutable/versioned resources. Local absolute paths, drive paths, UNC paths and file URIs are prohibited. Repo-relative evidence links must be paired with an artifact_commit_sha (full SHA) identifying the repository snapshot holding the artifact. Source commit_sha separately identifies what was tested or demonstrated.
- Canonical logical references are strings `kind:project_id/id`, optionally suffixed `#revision` for a versioned record. Each token excludes whitespace, /, # and :; kind is lowercase kebab case. Examples: `requirement:incident-tracker/AC-STATUS-03`, `dataset:incident-tracker/synthetic-incidents-v1`, `defect:incident-tracker/DEF-007`, `privacy-review:incident-tracker/PRIV-001`, `approval:factory-core/APP-001`.
- A test execution always uses `test-run:project_id/test_case_id#run_id` (the suffix is a run ID, not a revision). Example: `test-run:incident-tracker/IT-WF-007#run-007-001`. There is no alternate object form.
- Review/portfolio snapshot references require a positive integer suffix: `review:incident-tracker/RV-IT-001#1`, `portfolio-evidence:incident-tracker/EVID-IT-014#1`. A logical ID identifies the continuing record; (logical ID, revision) identifies a unique snapshot. Revision starts at 1 and increments by one; previous_revision_ref is absent at 1 and required thereafter, pointing to exactly the preceding revision of the same record. Historical snapshots remain immutable.
- Fields typed reference accept the appropriate canonical logical reference or an immutable HTTPS URI. Logical references must resolve through the project mapping/index to an inspectable record and pinned artifact location. Free-text evidence may explain a reference but cannot substitute a nonresolvable ID. artifact_ref is specifically a path/HTTPS URI, never a logical-record string.
- Preferred evidence path: evidence/<project_id>/<kind>/<artifact-name>. Projects document exceptions and resolution in their mapping.
- Production evidence must exist and be inspectable at its pinned revision. Documentation's synthetic examples demonstrate shape only: sample SHAs, IDs and artifact paths are fictional, not claims of executed tests or existing files.

## Timestamps
All timestamps use RFC 3339 UTC with mandatory Z, seconds, and optional exactly three fractional digits: YYYY-MM-DDTHH:mm:ss[.sss]Z. Dates must be calendar-valid; date-only values, offsets and leap seconds are unsupported in v0. Compare instants (missing milliseconds mean .000), not raw strings. Occurrence timestamps describe the event time, never ingestion time. If ingestion timing matters, store a separately documented metadata.recorded_at following this profile. No ingestion ordering is inferred from occurrence time.

## Closed enums and extensions
Core enum values are closed and case-sensitive. Required Core categories must be present on every record, including extended records. Unknown Core enum values are invalid: consumers reject or quarantine with a visible validation error, never coerce to success or approve a gate.
Every top-level record may carry optional `metadata` (object) for safe project extensions. Use metadata.project_subtype for a local subtype and document its mapping to the required Core category. Unreserved metadata keys may be preserved/ignored by Core consumers and cannot change Core validation or gate meaning. Core-reserved keys below are normative and must not be ignored when present. Unknown top-level fields are invalid. Project-owned event_type, workflow state names, reason_code and error_code are open strings documented in the project mapping. Additional Core enum values require a versioned contract change.

Shared actor/trigger enum: human = person; system = deterministic process; agent = model-driven actor; external = actor outside the project boundary. Actor kind conveys no authority to approve.

## Core-reserved metadata keys
| Key | Type / condition | Meaning |
|---|---|---|
| project_subtype | string, optional | Local subtype mapped to the required Core category |
| recorded_at | timestamp, optional | Ingestion time; must not precede occurred_at when both exist |
| execution_method | enum manual/automated, optional on TestEvidenceRecord | How the test was executed |
| supersedes_id | canonical logical reference, optional | Same-project/kind prior record corrected by this new record |
| old_status | Exception status enum | Required on exception status-change AuditEvent; absent on creation |
| new_status | Exception status enum | Required on exception creation/status-change AuditEvent |
| approval_ref | decision reference | Required on exception status-change AuditEvent when the exception contract requires approval |

An exception-history AuditEvent is identified by entity_type=exception plus event_type=exception_created or exception_status_changed. The Exception contract defines the remaining history invariants. A supersedes_id links a correction but never removes the original from history or gate evaluation. A superseded failed test or unresolved finding remains evidence and must be explicitly reconciled through the test/review rules; a link alone cannot cancel a blocker. Review/portfolio snapshot ordering uses revision/previous_revision_ref instead of supersedes_id. Unreserved metadata is extension data, not a substitute for these fields.

## Data safety
DATA_HANDLING applies to all fields, free text, metadata, attachments and references. Public/Synthetic records use pseudonymous person/team identifiers; no reversible link to confidential identities belongs in examples. Authorized Personal data must be minimized and separately documented with its authorization and audience. Public/portfolio release requires explicit privacy review; intentional Personal disclosure requires Product Owner approval linked in the evidence record. Secrets, credentials, production/customer and employer-confidential content remain prohibited here. Metadata is not an escape hatch.

## History
Audit events, workflow transitions and test executions are append-only. Corrections are new records linked through metadata.supersedes_id; originals remain inspectable. A corrected workflow history requires explicit project reconciliation and recomputation of its state, never silent alteration of transition order. Workflow state and exception state are current snapshots backed by history. Portfolio evidence and review reconciliation may evolve only with an inspectable revision history; never replace the original artifact or finding without retaining it.
