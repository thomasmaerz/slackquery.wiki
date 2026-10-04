# Testing and Benchmarks

## Repository checks

Run from the project root:

```bash
uv run pytest
uv run ruff check .
uv run mypy src/slackquery
```

The suite covers:

- canonical projection and tombstoning;
- content-addressed, resumable embedding behavior;
- strict model identity and vector validation;
- immutable build, validation, publication, retention, and rollback behavior;
- lexical, semantic, and hybrid retrieval;
- FTS query sanitization and parameterized filters;
- cursor binding and rejection;
- MCP tools, resources, liveness, and readiness;
- Dagster definitions and blocking integrity checks;
- container and deployment contracts.

## Measurement context

The measurements below use a **representative ~46k-document corpus** with
normalized 512-dimensional vectors and exact cosine scan. They preserve one
observed performance record while omitting deployment identities, exact corpus
counts, hardware model, host details, artifact names, and model digest.

> [!WARNING]
> This is a throughput and latency benchmark, explicitly **not a relevance
> evaluation**. It does not establish answer correctness, retrieval quality, or
> user satisfaction.

## Embedding throughput

Synthetic short-document requests were measured after warmup:

| Batch | Elapsed | Throughput |
|---:|---:|---:|
| 1 | 36.3 ms | 27.6 docs/s |
| 32 | 155.6 ms | 205.7 docs/s |
| 128 | 602.6 ms | 212.4 docs/s |

Transport changes do not require re-embedding when model revision, prefixes,
dimension selection, normalization, and recipe are all verified as identical.

## Retrieval latency

Eight representative queries, three iterations each:

| Mode | Requests | p50 | p95 | Maximum |
|---|---:|---:|---:|---:|
| Lexical BM25 | 24 | 70.62 ms | 79.10 ms | 84.05 ms |
| Semantic exact cosine | 24 | 219.67 ms | 259.97 ms | 301.60 ms |
| Hybrid RRF | 24 | 266.94 ms | 309.69 ms | 329.19 ms |

Exact scan met the measured interactive target, so approximate indexing was not
justified by this performance record.

## Artifact build

Building and indexing the representative corpus into an immutable DuckDB artifact
took **6.75 seconds**. Checksum validation and a fresh read-only open completed
before publication.

## What these numbers do not prove

No human-judged relevance benchmark was included. Therefore:

- hybrid RRF has not been shown to outperform either single retriever;
- no nDCG, MRR, Recall@k, precision, or success@k result should be inferred;
- latency on another CPU, accelerator, filesystem, network, or corpus may differ;
- synthetic embedding throughput may not represent production message lengths;
- capability promotion remains blocked on relevance evidence.

## Required relevance evaluation

Create a versioned set of real information needs covering:

- exact errors and exception text;
- tickets, commits, URLs, filenames, products, names, channels, and acronyms;
- paraphrased how, why, and decision questions;
- incident chronology and thread-specific questions;
- rare terms, misspellings, and no-answer cases;
- file-to-message and message-to-file discovery if file chunks are introduced.

Pool candidates from BM25, semantic search, several RRF settings, and future
retrievers. Knowledgeable reviewers should judge answer-bearing messages or
threads. Report nDCG@10, MRR@10, Recall@10/50/100, success@k, zero-result and
false-positive rates, and quality/latency by query slice.

Default RRF (`k=60`, window `100`, equal weights) is a baseline to test, not an
unchangeable conclusion.

## Benchmark hygiene

- Record a sanitized corpus-size band, artifact/generation aliases, backend
  class, query-set version, concurrency, warmup, and iteration count.
- Keep exact internal identifiers and source messages in private benchmark logs.
- Separate embedding-server time from DuckDB retrieval time where possible.
- Preserve raw observations and report percentiles rather than averages alone.
- Compare ANN recall with exact top-k before introducing approximate retrieval.
- Use documented train/tuning and evaluation splits.
- Treat archived content, judgments, and failure examples as sensitive data.

See [[Retrieval and RRF|Retrieval-and-RRF]] and
[[Design Decisions|Design-Decisions]].
