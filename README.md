# HR Knowledge & Compliance Assistant

*A sanitized, documentation-first portfolio case study of an agent-facing HR knowledge and compliance service.*

> **Portfolio / confidentiality notice**
>
> This repository is an independently prepared, sanitized description of engineering concepts and workflows. It is not the employer's source code, product documentation, or an authorized release of internal architecture. It contains no company data, customer records, credentials, proprietary source code, private endpoints, or deployment identifiers. Publish or retain project-specific claims, metrics, diagrams, and attribution only if permitted by your employment agreement and company policy.

## Overview

HR AI applications can produce job descriptions, interview materials, and other HR content that must be grounded in approved policy documents and applicable guidance. A language model alone cannot reliably guarantee that every claim is sourced or that generated content follows policy.

This case study describes a service that supports an AI workflow in three stages:

1. **Retrieve grounded context** from approved knowledge sources and return source references.
2. **Provide checkable guardrails** that describe what generated content must include, must avoid, or must send for human review.
3. **Validate generated output** against those guardrails and return a verdict with evidence and suggested corrections.

The central design principle is: **models propose; deterministic code verifies and decides.**

## What the service does

- Accepts a question or HR content context from an upstream application.
- Removes or masks personal information before model processing.
- Resolves relevant topics and jurisdictions.
- Retrieves relevant passages using hybrid keyword and vector search.
- Reranks candidates with a cross-encoder.
- Generates structured answers and rules with source references.
- Verifies citations and evidence in application code.
- Checks generated text against baseline and source-derived rules.
- Returns `compliant`, `non_compliant`, or `needs_review` outcomes.
- Uses bounded execution time and safe fallbacks when a dependency is slow or unavailable.

## Architecture at a glance

See [the architecture overview](docs/architecture.md) and [the request lifecycle](docs/request-lifecycle.md).

```mermaid
flowchart LR
    A[HR application / AI agent] --> B[API service]
    B --> C[Input sanitization]
    C --> D[Entity and jurisdiction resolution]
    D --> E[Hybrid retrieval]
    E --> F[Cross-encoder reranking]
    F --> G[Structured LLM generation]
    G --> H[Deterministic verification]
    H --> I[Grounded response / guardrails / verdict]
    J[(Tenant-approved documents)] --> E
    K[(Shared legal and guidance corpus)] --> E
```

## Core engineering areas

| Area | Design |
|---|---|
| API and orchestration | Python, FastAPI, typed request/response models, LangGraph |
| Retrieval | PostgreSQL full-text search and pgvector vector similarity |
| Ranking | Reciprocal rank fusion followed by cross-encoder reranking |
| Embeddings | A consistent embedding model shared by ingestion and query-time retrieval |
| LLM integration | Provider-configurable chat models and structured outputs |
| Verification | Application-code checks for source references, evidence, and rule IDs |
| Privacy | PII scrubbing before model calls; resume text excluded from persistent logs |
| Tenant isolation | Tenant-aware data access and database-enforced row-level controls |
| Reliability | Per-stage budgets, bounded overall runtime, fallbacks, and observability |
| Quality | Unit/integration tests, retrieval evaluation, coverage, static analysis, CI/CD |

## Repository contents

- `docs/architecture.md` — components, boundaries, and data flow
- `docs/request-lifecycle.md` — staged workflow and conditional paths
- `docs/retrieval-and-ranking.md` — hybrid retrieval, fusion, and reranking
- `docs/guardrails-and-verification.md` — trust levels, rules, and deterministic verdicts
- `docs/privacy-and-tenant-isolation.md` — privacy and tenant isolation principles
- `docs/reliability-and-testing.md` — time budgets, fallbacks, tests, and delivery
- `docs/evaluation-and-limitations.md` — evaluation approach and honest limitations
- `docs/ml-entity-extraction-experiment.md` — experimental entity extraction work and status
- `docs/portfolio-contribution.md` — suggested first-person project description
- `docs/glossary.md` — key terminology
- `diagrams/` — editable Mermaid diagrams
- `examples/` — fictional, non-production JSON examples

## Important scope boundary

This repository is **documentation and illustrative examples**, not a runnable clone of an internal service. The examples use fictional data and simplified schemas. They must not be represented as the original production API contract or source code.

## Suggested portfolio description

> Designed and developed an agent-facing HR knowledge and compliance service using Python, FastAPI, LangGraph, PostgreSQL/pgvector, hybrid retrieval, cross-encoder reranking, and structured LLM outputs. The workflow retrieves approved knowledge, produces source-backed context and checkable guardrails, and validates generated content through deterministic application logic with human-review escalation and bounded fallbacks.

Adjust this description to match your actual ownership and only publish employer-specific details with authorization.

## Local preview

GitHub renders Mermaid diagrams in Markdown. No build step is required to read the documentation.

## License

No license is included intentionally. Add a license only after deciding what rights you want to grant over your independently authored documentation and examples.
