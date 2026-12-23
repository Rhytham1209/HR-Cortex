# Reliability, testing, and delivery

## Bounded execution

The request workflow uses per-stage time budgets and an overall deadline. A stage should receive the smaller of its own budget and the remaining request time, reserving enough time to format a response.

On timeout or exception:
- Run a bounded fallback.
- Record the stage status and timing.
- Continue where safe.
- Mark the response as partial or requiring review when the fallback affects confidence.
- Never represent an incomplete search as proof that no source exists.

CPU-heavy model operations should not block the asynchronous event loop.

## Fallback examples

| Stage | Safe fallback |
|---|---|
| Entity extraction | Continue without optional entities or use a safe default scope |
| Retrieval | Return partial status rather than claiming no evidence exists |
| Reranking | Keep the original retrieval order |
| Answer generation | Return supported quoted passages |
| Guardrail generation | Return baseline rules only |
| Compliance checking | Return `needs_review` |
| Context persistence | Return a response without a reusable context reference |

## Database reliability

Connection pools should detect stale connections, use bounded wait/connect/statement timeouts, and recover from transient disconnects. Tenant-specific pools should have bounded size and lifecycle controls.

Database migrations should be versioned, repeatable where appropriate, and checksummed so an already-applied migration cannot silently change.

## Testing strategy

A useful test suite includes:

- Unit tests for sanitization, rule validation, jurisdiction matching, and verdict calculation.
- Graph tests with fake retrievers, rerankers, stores, and model clients.
- Timeout and fallback tests for every stage.
- Tenant isolation tests.
- API contract and authentication tests.
- Integration tests against a controlled test database.
- Property-based or fuzz tests for parsers and input sanitizers.
- Evaluation tests for retrieval and not-found behaviour.

## CI/CD quality gates

A typical pipeline:
1. Install pinned dependencies.
2. Run formatting/linting and static checks.
3. Run tests and collect coverage.
4. Run static analysis and security checks.
5. Build a container image.
6. Publish and deploy only through an authorized release process.
7. Wait for health/readiness checks and verify the deployed artifact.

The portfolio documentation describes the approach, not the employer's internal pipeline configuration.
