# Data Handling Standard

- Version: 0.1
- Status: Draft
- Owner: Product Owner
- Last reviewed: 2026-10-02

## Data classes
### Public
Information intentionally public and safe to publish.

### Synthetic
Artificial data created for testing/demonstration and not derived in a reversible way from confidential records.

### Personal
Personal data that is authorized for use but should be minimized and kept out of public artifacts unless intentionally disclosed.

### Employer-Confidential
Employer, customer, patient/member, proprietary, credential, production, or otherwise confidential material. This class is prohibited from the repository and from LLM prompts unless explicit authorization exists and the chosen system is approved for that data.

## Repository rules
Allowed by default:
- Public
- Synthetic
- Minimal authorized Personal data when necessary

Prohibited by default:
- credentials, tokens, API keys, certificates
- production/customer datasets
- employer-confidential data
- raw exports containing tenant/environment secrets or identifiers that are not needed

## LLM prompt rules
Do not paste Employer-Confidential material, credentials, production/customer records, or secrets into ChatGPT or Claude.
Use synthetic or sanitized examples.

## Power Platform
Before committing solution exports:
- inspect connection references
- inspect environment URLs/IDs
- remove local secrets/config
- prefer unpacked, reviewable solution source
- keep environment-specific configuration outside source where possible

## Accidental exposure runbook
1. Stop further sharing/push.
2. Rotate/revoke any exposed credential immediately.
3. Notify the Product Owner.
4. Remove the secret/data from the current tree.
5. Purge it from git history if committed.
6. Re-review affected logs/artifacts.
7. Record the incident and prevention action.

## Public-release gate
Before making a repository/artifact public, perform a data/privacy review and confirm only Public/Synthetic content remains unless intentional Personal disclosure is approved.
