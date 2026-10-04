# Design Decisions

These decisions describe the implemented system and the evidence required before
increasing complexity.

## Immutable serving artifacts

**Decision:** enrich data in a Slackquery-owned state database, then create a new
immutable DuckDB artifact for serving.

**Why:** immutable artifacts isolate readers from pipeline writes, enable
fresh-process validation, make checksums meaningful, and provide an atomic
rollback boundary.

**Rejected:** serving directly from the canonical archive or mutable enrichment
state.

## Canonical ownership stays upstream

**Decision:** attach the canonical DuckDB database read-only and write only to
Slackquery-owned state and artifact locations.

**Why:** one system remains authoritative for ingestion truth. Search-specific
projection and enrichment cannot alter the archive.

## One vector space for documents and queries

**Decision:** use one general-purpose embedding model and one transformation
contract for indexed messages and search queries.

**Why:** direct cosine comparison requires compatible vector spaces. Separate
models would require independent retrievers and another fusion layer even if
their output dimensions matched.

## Complete vector-generation identity

**Decision:** pin model revision, native and stored dimensions, prefixes,
truncation order, normalization, metric, and text-recipe version.

**Why:** a model name or endpoint URL does not establish vector compatibility.
The full generation contract does.

**Consequence:** a transport may change without re-embedding only when every
vector-defining property is verified as identical. The exact expected revision
is deployment configuration and is intentionally not published here.

## Exact cosine before ANN

**Decision:** use exact cosine scan over normalized fixed-width vectors.

**Why:** measured semantic and hybrid latency meet the current interactive target
at the representative corpus scale. Exact retrieval is deterministic, easy to
operate, and provides the reference set for future ANN recall evaluation.

**Deferred:** persisted HNSW or another vector engine. Introduce ANN only when an
accepted latency or cost SLO is missed and Recall@k against exact retrieval meets
an agreed threshold.

## Independent lexical and semantic retrievers

**Decision:** retain both BM25 and semantic retrieval.

**Why:** archives contain exact incident strings, ticket references, URLs,
filenames, code, and acronyms where lexical matching excels, alongside conceptual
or paraphrased questions where embeddings can help.

## RRF instead of raw-score addition

**Decision:** fuse bounded lexical and semantic rankings with equal-weight
reciprocal rank fusion.

**Why:** BM25 and cosine values have incompatible, query-dependent scales. RRF
uses rank, handles candidates missing from one list, and avoids fragile score
calibration.

**Caveat:** RRF is a baseline, not a relevance conclusion. Human-judged
evaluation remains required.

## Atomic messages as retrieval units

**Decision:** index and rank individual messages, then fetch bounded channel or
thread context on demand.

**Why:** atomic messages preserve precise citations, reduce edit cost, avoid
duplicating whole threads in every vector, and reduce truncation of the matching
reply.

**Future evaluation:** add thread-aware representations as a separate retriever
without discarding atomic retrieval.

## Structured MCP instead of SQL access

**Decision:** expose bounded, read-only tools over MCP Streamable HTTP.

**Why:** structured tools enforce limits, parameterized filters, stable records,
provenance, and a smaller security surface than arbitrary SQL or filesystem
access.

## Durable state outside orchestration metadata

**Decision:** keep per-item embedding state, retries, leases, vectors, and build
history in the state database rather than relying on Dagster events.

**Why:** work survives process and orchestration restarts and can resume without
treating the control plane as the data store.

## Capability tiers

| Tier | Evidence gate |
|---|---|
| Bronze | Existing implementation plus a completed human-judged relevance baseline |
| Silver | Judged contextual retrieval, optional file chunks, safe generation migration, and quality regression gates |
| Gold | Demonstrated need and measured benefit for ANN, reranking, advanced fusion, blue-green serving, formal SLOs, and disaster-recovery rehearsal |

The core Bronze implementation exists, but promotion remains incomplete until
the relevance gate is met.

## Decision triggers

- Add ANN only when exact scan misses an accepted latency or cost SLO.
- Add a reranker only when judged quality gain justifies latency and complexity.
- Add file chunks only after reliable attachment extraction exists and is
  evaluated independently.
- Change RRF parameters only from recorded judged experiments.
- Change vector identity only through a new generation and explicit migration.
- Expand the public surface only with bounded inputs, stable provenance, and
  equivalent access control.

See [[Testing and Benchmarks|Testing-and-Benchmarks]] and
[[Embeddings and Model Identity|Embeddings-and-Model-Identity]].
