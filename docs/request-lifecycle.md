# Request lifecycle

The workflow is a conditional graph rather than a single linear prompt. A request can take short-circuit paths for greetings, unsupported topics, expired context, cached context, or missing evidence.

## Seven-stage conceptual pipeline

```mermaid
flowchart TD
    A[1. Input and sanitization] --> B[2. Entity and jurisdiction resolution]
    B --> C[3. Hybrid retrieval]
    C --> D[4. Reranking]
    D --> E{Evidence sufficient?}
    E -- Yes --> F[5. Structured generation]
    E -- No --> G[Safe not-found / review response]
    F --> H[6. Deterministic validation]
    H --> I{Citations and rules valid?}
    I -- Yes --> J[7. Format response and audit]
    I -- Retry permitted --> F
    I -- No --> K[Fallback / needs review]
    G --> J
    K --> J
```

## Stage responsibilities

### 1. Input and sanitization

- Validate the request shape and input lengths.
- Identify request type: question, job-description context, resume context, or generated output to validate.
- Remove or mask personal information before model or retrieval processing.
- Flag requests that imply a hiring decision.
- Reuse a valid context record when appropriate.

### 2. Entity and jurisdiction resolution

Extract useful signals such as location, policy topic, department, employment type, job title, and event date. Resolve locations into a jurisdiction hierarchy so retrieval can apply the right geographic scope.

The documented implementation used rule-based gazetteers and phrase lists at runtime. A learned entity model was an experiment, not a production replacement.

### 3. Hybrid retrieval

Search keyword and vector indexes in parallel across permitted knowledge tiers. Apply tenant, document type, approval, date, department, and jurisdiction filters before ranking candidates.

### 4. Reranking

Use a cross-encoder to score each candidate passage against the request. Keep the best-supported passages for generation. A fallback can retain the original retrieval order if reranking is unavailable.

### 5. Structured generation

Generate one of the following, depending on the operation:

- A grounded answer with sentence-level source references.
- A set of checkable guardrails.
- Judgements about whether generated output satisfies the guardrails.

Use typed structured outputs rather than parsing arbitrary free-form model text.

### 6. Deterministic validation

Validate source references, numeric claims, rule identifiers, evidence quotes, and output findings in application code. The model may suggest a finding; code decides whether the finding is valid and how it affects the verdict.

### 7. Response and audit

Return a stable response shape, ordered sources, status, findings, and review indicators. Persist only sanitized audit metadata needed for debugging and accountability.

## Three-step agent integration

1. **Get context** before writing.
2. **Get guardrails** and include them in the agent's generation instructions.
3. **Validate output** after writing, then fix and recheck within a bounded retry policy or escalate to a person.

A reviewer remains responsible for decisions that require human judgement.
