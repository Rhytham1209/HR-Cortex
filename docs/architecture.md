# Architecture

## Purpose

The service acts as a knowledge and compliance layer between an HR AI application and the content it generates. It does not replace the upstream agent. It supplies grounded context before generation and validates the result afterward.

## Logical components

1. **API boundary** — authenticates the caller, validates the request, and derives tenant identity from trusted credentials rather than accepting a tenant identifier from an untrusted request body.
2. **Input preparation** — classifies the request, sanitizes personal information, and reuses eligible session context.
3. **Entity and jurisdiction resolution** — identifies policy topics, departments, employment types, dates, and relevant locations.
4. **Knowledge retrieval** — searches tenant-approved material and shared reference knowledge under explicit scope and validity filters.
5. **Reranking** — scores candidate passages against the request and retains the most relevant evidence.
6. **Structured generation** — asks a configured language model for typed answers, guardrails, or compliance findings.
7. **Verification and response** — checks model output against retrieved evidence, computes the final verdict in code, and returns a structured response.

## Three logical data domains

A production design can separate data into distinct trust and ownership boundaries:

- **Tenant knowledge** — approved policies, procedures, templates, and their versions.
- **Shared reference knowledge** — jurisdiction-specific legal/public guidance and curated general HR guidance.
- **Service metadata** — tenant registry, configuration, short-lived context, rule-set cache, and audit metadata.

The actual physical database layout is implementation-specific. Do not publish internal database names, tenant identifiers, connection strings, schema dumps, or migration files.

## Architecture diagram

```mermaid
flowchart TB
    subgraph Clients
      A[HR AI agent]
      B[Authorized reviewer / test UI]
    end

    subgraph Service["Knowledge & compliance service"]
      C[Authenticated API]
      D[Input validation and PII scrub]
      E[Entity / jurisdiction resolution]
      F[LangGraph workflow]
      G[Evidence verification]
      H[Response formatter and audit]
      C --> D --> E --> F --> G --> H
    end

    subgraph Knowledge["Knowledge sources"]
      I[(Tenant-approved documents)]
      J[(Shared reference corpus)]
    end

    subgraph Models["Model services"]
      K[Embedding model]
      L[Cross-encoder reranker]
      M[LLM provider]
    end

    A --> C
    B --> C
    F <--> I
    F <--> J
    F --> K
    F --> L
    F --> M
    H --> A
    H --> B
```

## Design boundaries

- Document ingestion is a separate responsibility. The query service consumes indexed chunks and does not need to own the write path.
- The query embedding model must be compatible with the model used to create document embeddings.
- Tenant identity must come from authenticated credentials or trusted server-side mapping.
- The LLM is not the authority for access control, evidence validity, or final compliance verdicts.
- Public or lower-trust information must not silently override approved tenant policy or authoritative legal sources.

## Technology choices

The documented implementation used Python, FastAPI, LangGraph/LangChain, Pydantic, PostgreSQL, pgvector, full-text search, sentence-transformer models, OpenAI-compatible model integration, Docker, automated testing, static analysis, and a CI/CD pipeline.

Use these as a factual technology list only where you personally used or can explain them.
