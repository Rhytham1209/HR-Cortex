# Privacy, security, and tenant isolation

This document describes security principles at a portfolio level. It intentionally omits internal authentication formats, private endpoints, database names, network topology, and operational secrets.

## Data minimization

- Scrub personal information before model calls and retrieval where applicable.
- Do not send raw resume text to answer-generation models unless there is a documented, approved need.
- Avoid persisting raw resume content in context caches or audit records.
- Sanitize audit metadata again before writing it.
- Keep sample data fictional.

## Tenant isolation

Tenant identity must be established from authenticated credentials or a trusted server-side identity mapping. Do not trust a tenant/company identifier supplied by the caller as the authority for data access.

Enforce tenant boundaries in the data layer as well as the application layer. Database row-level security can provide defense in depth when configured and tested correctly.

Recommended controls:
- Use least-privilege application database roles.
- Set tenant context transactionally and reliably.
- Test cross-tenant access denial.
- Avoid shared caches that omit tenant identity from cache keys.
- Ensure retrieval filters are applied before content reaches the model.

## Secrets

- Load secrets from a secret manager, environment injection, or mounted secret file.
- Never commit API keys, tokens, DSNs, private certificates, or real `.env` files.
- Rotate any credential that may have been exposed.
- Keep `.env`, local settings, and generated credentials out of Git.
- Do not paste secrets into logs, issue trackers, screenshots, or demo recordings.

## Prompt injection and untrusted content

Treat retrieved documents, resumes, and generated output as untrusted data rather than instructions. Delimit untrusted content in model prompts, but do not rely on prompt wording alone. Use code-level authorization and verification for actions and verdicts.

## UI safety

If a demo UI is created, render API content as text by default, apply a restrictive Content Security Policy, avoid unsafe HTML rendering, and do not store long-lived credentials in browser storage.

## Publication checklist

Before making a portfolio repository public, verify that it contains:
- No company source code or proprietary snippets.
- No customer, candidate, employee, or policy data.
- No internal hostnames, private URLs, tenant identifiers, or infrastructure names.
- No credentials or secrets, including in Git history.
- No internal screenshots or documents.
- No unapproved metrics or claims.
- No employer trademarks or product names unless permitted.
