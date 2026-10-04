# Embeddings and Model Identity

Slackquery uses one logical embedding generation for document indexing and
semantic queries. Backend transport may change only when the generated vector
space remains provably compatible.

## Model contract

| Property | Contract |
|---|---|
| Model family | Configured embedding model suitable for retrieval |
| Revision | Exact expected provider revision or digest, configured privately |
| Native dimension | Verified from the endpoint |
| Stored dimension | `512` |
| Document prefix | `search_document: ` |
| Query prefix | `search_query: ` |
| Transformation | Select the first 512 values, then L2-normalize |
| Similarity | Cosine |
| Text recipe | Versioned message recipe |

The operation order matters: validate the native vector, select the configured
dimensions, reject non-finite or zero-norm values, then normalize. Documents and
queries must follow the same dimension and normalization contract.

The exact model digest is deliberately omitted from public documentation. Obtain
the expected revision through deployment configuration or a trusted release
record, never by copying an unverified value from an endpoint.

## Backend configuration

Slackquery can use a primary embedding service or a compatible fallback. Generic
examples:

```text
EMBEDDING_BACKEND=pytorch
PYTORCH_EMBEDDING_BASE_URL=https://embeddings.example.com
```

```text
EMBEDDING_BACKEND=ollama
OLLAMA_EMBEDDING_BASE_URL=https://ollama.example.com
```

`EMBEDDING_BASE_URL` can be used as a common override. Keep model endpoints on a
trusted network and use TLS or equivalent transport protection.

A backend is compatible only when it reports the configured model revision and
native dimension and returns vectors satisfying the complete transformation
contract. An accelerated backend may also expose a health endpoint that confirms
the expected execution device class; do not pin public documentation to a
specific hardware model.

## Verify before use

```bash
uv run slackquery embedding-status
```

The command should contact the selected backend and report its health, model,
revision, dimensions, device metadata, and selected transport. Verification must
fail closed on a revision or dimension mismatch.

Do not weaken checks to force an unknown model into an existing generation.
Equal model names are insufficient.

## Generation identity

A generation identifier is derived from vector-defining configuration, including
model name, full revision, stored dimension, and recipe version. Durable metadata
also records native dimension, prefixes, normalization, metric, and a
configuration hash.

Backend name and URL are observability metadata, not generation identity. This
allows transport changes without discarding valid vectors when compatibility has
been verified.

Create a new generation when any of these changes:

- model or revision;
- native or stored dimension contract;
- document or query prefix;
- selected dimensions or truncation order;
- normalization policy;
- distance metric;
- document text recipe.

Never combine vectors from different generations in one artifact.

## Document and query inputs

Projected document text includes workspace, channel, author, and message labels.
The embedding client adds `search_document: `. Semantic queries are stripped,
length-limited, and sent with `search_query: `.

Slackquery validates every response itself rather than trusting transport-level
truncation or normalization claims.

## Durable worker behavior

The worker:

1. verifies endpoint and model identity;
2. creates or validates generation metadata;
3. discovers active content without a matching successful vector;
4. claims a bounded batch under a lease;
5. sends batched embedding requests;
6. validates and transforms each vector;
7. checkpoints success or classified retryable/terminal failure;
8. repeats until the work bound or available work is exhausted.

Retry handling uses backoff with jitter and honors applicable `Retry-After`
responses. Expired leases can be reclaimed. Successful vectors survive worker
and Dagster restarts.

## Safe backend switch

Test the proposed transport without persisting the change:

```bash
EMBEDDING_BACKEND=ollama uv run slackquery embedding-status
```

Before changing production configuration:

1. Compare the full trusted model revision.
2. Confirm native and stored dimensions.
3. Confirm prefixes, selected dimensions, and normalization.
4. Run a semantic smoke query.
5. Confirm a no-change embedding run does not enqueue the corpus.

Do not re-embed solely because a compatible transport changed. Do create a new
generation when vector identity changed.

## Observed throughput

Warm synthetic short-document requests produced:

| Batch | Elapsed | Throughput |
|---:|---:|---:|
| 1 | 36.3 ms | 27.6 docs/s |
| 32 | 155.6 ms | 205.7 docs/s |
| 128 | 602.6 ms | 212.4 docs/s |

These are environment-specific performance observations, not a compatibility or
relevance guarantee. See [[Testing and Benchmarks|Testing-and-Benchmarks]].
