# Retrieval and ranking

## Why hybrid retrieval?

Keyword retrieval is useful for exact phrases, section names, legal terms, and numeric references. Vector retrieval is useful when the query uses different wording from the source. Combining both improves coverage.

## Retrieval stages

1. Normalize and embed the query using the same embedding model family/configuration used for indexed document chunks.
2. Run PostgreSQL full-text search.
3. Run pgvector similarity search.
4. Apply access, approval, document-type, department, jurisdiction, and effective-date filters.
5. Merge ranked lists with Reciprocal Rank Fusion (RRF).
6. Cross-encode the query and candidate passages.
7. Retain a bounded set of top passages for the generator.

## Reciprocal Rank Fusion

RRF combines ranked lists without requiring keyword and vector scores to share a common scale.

\[
RRF(d) = \sum_{r \in R} \frac{1}{k + rank_r(d)}
\]

Here, `d` is a candidate passage, `R` is the set of ranked result lists, and `k` is a smoothing constant. The documented implementation used `k = 60` and a bounded candidate list.

## Cross-encoder reranking

A bi-encoder creates query and passage embeddings independently, making retrieval efficient. A cross-encoder reads the query and passage together and produces a relevance score. It is more expensive, so it is applied only to the smaller candidate set returned by retrieval.

The implementation experimented with splitting long passages into shorter windows and batching them to reduce padding and improve latency.

## Version and jurisdiction filters

- Select the document version valid for the request's event date.
- Do not combine unrelated jurisdiction scopes.
- Prefer the most specific applicable location while retaining parent jurisdiction rules where relevant.
- Apply department-specific policies only when the request matches that department.
- Keep source trust and provenance attached to each passage.

## Embedding consistency

The query embedding model must match the model used during ingestion. Changing one side without re-embedding the corpus can sharply reduce vector retrieval quality. Treat the model identifier and vector dimensions as a versioned contract.

## Evaluation

Measure more than answer quality:

- Source recall / expected-document recall.
- Candidate recall before and after reranking.
- Hit rate at the final context size.
- Not-found accuracy and false not-found rate.
- Latency percentiles for each stage.
- Fallback frequency and timeout rate.

The source guide describes a small internal retrieval evaluation. Do not present it as a broad benchmark or generalizable production guarantee.
