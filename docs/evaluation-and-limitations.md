# Evaluation, operational status, and limitations

## Evaluate the system in separate dimensions

A RAG and compliance service should not be reduced to one accuracy number.

| Dimension | Example measurement |
|---|---|
| Retrieval | Expected-source recall, candidate recall, hit rate |
| Answer grounding | Citation validity, supported-claim rate, unsupported sentence rate |
| Not-found behaviour | Not-found accuracy, false not-found rate |
| Guardrails | Source validity, rule coverage, severity correctness |
| Compliance | Finding precision, evidence validity, verdict correctness |
| Reliability | Timeout rate, fallback share, error rate |
| Performance | p50/p95/p99 latency by stage |
| Privacy | PII leakage tests, tenant isolation tests, audit scrubbing checks |

## Reported results: handle carefully

The supplied internal guide reports several project-specific measurements, including a retrieval cutoff experiment on a small question set, a bounded request deadline, a test-suite result, and a trial entity-extraction experiment.

These are **internal measurements, not independently verified public benchmarks**. The entity-model trial used a very small development set and the guide explicitly says it demonstrated the training pipeline rather than proving model quality.

Before publishing any exact number:
1. Confirm that the number is still current.
2. Confirm its definition and test conditions.
3. Confirm that the company permits public disclosure.
4. Include sample size and limitations.
5. Do not convert an internal test result into a production guarantee.

This public portfolio version intentionally avoids making the exact internal figures a headline claim.

## Known limitations described in the project guide

- Some model-generation stages exceeded their configured stage budgets and relied on safe fallbacks. Faster model configuration or adjusted budgets remained an open item.
- The entity-extraction model was experimental and was not integrated into the production request path. Runtime entity extraction remained rule-based.
- The entity experiment's development set was too small to support a strong quality claim; a larger independently labelled gold set was still required.
- Additional operational and product sign-offs were required before full live rollout.
- The web UI did not have the same automated unit-test coverage as the backend.
- Retrieval evaluation used a limited question set and required expansion and retuning.

## How to discuss limitations

A strong engineering portfolio is honest about what is complete, experimental, and pending. State the boundary clearly:

- **Implemented:** describe only functionality confirmed in the guide and personally delivered.
- **Experimented with:** describe the training pipeline and trial evaluation without claiming production integration.
- **Pending:** describe the data, sign-off, operational, or latency work still required.

Do not claim that an experimental model is serving production traffic or that a dev deployment is equivalent to a fully live customer deployment.
