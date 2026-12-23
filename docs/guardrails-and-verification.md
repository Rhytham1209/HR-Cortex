# Guardrails and deterministic verification

## Why guardrails?

An HR agent can generate text that is unsupported, inconsistent with policy, legally inappropriate, or too close to making a decision about an individual. The service turns relevant source material into explicit, checkable constraints and validates the generated text against them.

## Rule types

| Type | Meaning | Example |
|---|---|---|
| `MUST` | Required content or condition | Include an approved compensation range when the source requires it |
| `MUST_NOT` | Prohibited content | Do not include candidate personal data |
| `NEEDS_REVIEW` | Human judgement is required | A hiring recommendation must be reviewed by a person |

Each rule should carry a stable identifier, severity, source reference, and a machine-readable check hint where possible.

## Trust and source precedence

A general trust model can distinguish:

1. Tenant-approved documents.
2. Applicable law and official government guidance.
3. Curated HR guidance.
4. Public web information.
5. AI-generated summaries of public information.

Only sources explicitly authorized by policy should be allowed to create blocking rules. Lower-trust sources can inform context but should not silently override tenant policy or authoritative sources.

When authoritative documents conflict, preserve the conflict and request human review rather than inventing a resolution.

## Baseline safeguards

The documented system always included baseline protections such as:

- Avoid protected-attribute criteria in generated hiring content.
- Route hire/reject/rank/shortlist recommendations to a human.
- Avoid exposing candidate personal data.

The exact policy wording and protected-attribute list should be reviewed by legal/compliance teams before use in a real product. This portfolio repository intentionally does not publish a legal policy template.

## Verification model

The key principle is **models propose; code verifies**.

For generated answers:
- Every sentence must reference a retained source.
- A citation must point to a source actually returned for the request.
- Numeric claims must be supported by the cited passage.
- Unsupported sentences are dropped or replaced with quoted source material.

For guardrails:
- A rule must reference an allowed source.
- A rule identifier must be known to the validator.
- Severity must respect the trust level of the source.
- Rules that cannot be validated should be escalated rather than treated as passed.

For compliance findings:
- The model may identify a possible violation and quote evidence.
- Code checks that the rule exists and the quoted evidence appears in the submitted output.
- Code computes the final verdict.

## Verdicts

| Verdict | Meaning |
|---|---|
| `compliant` | No blocking failure or unresolved review condition was found |
| `non_compliant` | A blocking rule was violated by evidence that is allowed to fail the output |
| `needs_review` | Evidence conflicts, a check is inconclusive, or human judgement is required |

A non-blocking suggestion can still be returned alongside a compliant verdict.

## Retry and escalation

A generated output may be corrected and revalidated for a limited number of rounds. If the issue remains unresolved, or the rule requires human judgement, the service should return a review state with evidence and suggested next steps.
