# Retrieval and RRF

Slackquery provides lexical, semantic, and hybrid retrieval over one immutable
artifact. Every mode returns message-level records with source provenance.

## Lexical retrieval

Lexical mode uses DuckDB FTS/BM25 over normalized lexical text.

| Option | Value |
|---|---|
| Stemmer | `none` |
| Stopwords | `none` |
| Lowercase | enabled |
| Accent stripping | enabled |

Query text is length-capped, tokenized with a conservative allowlist, limited to
a bounded token count, and safely quoted for the generated FTS macro. Metadata
filters remain parameterized.

Use lexical mode for exact errors, ticket references, identifiers, URLs,
filenames, code, acronyms, names, and distinctive phrases.

## Semantic retrieval

Semantic mode:

1. adds the configured query prefix;
2. calls the verified private embedding endpoint;
3. applies the configured dimension selection;
4. validates and L2-normalizes the query vector;
5. computes exact cosine similarity against filtered stored vectors;
6. orders by descending similarity.

This is an exact scan, not ANN. It avoids approximate-index recall risk and acts
as a deterministic reference at the current corpus scale.

## Hybrid retrieval

Hybrid mode obtains bounded lexical and semantic candidate lists independently.
It does not add BM25 and cosine values because their scales and distributions are
not comparable.

For document `d`, equal-weight reciprocal rank fusion is:

```text
RRF(d) = lexical contribution + semantic contribution

lexical contribution  = 1 / (60 + lexical_rank(d))  when present, otherwise 0
semantic contribution = 1 / (60 + semantic_rank(d)) when present, otherwise 0
```

| Parameter | Default |
|---|---:|
| RRF `k` | `60` |
| Candidate window per retriever | `100` |
| Lexical weight | `1.0` |
| Semantic weight | `1.0` |

The union is ordered by fused score with a stable document tie-break. Results
include component rank and score as well as fused score.

RRF is a robust baseline, not a proven relevance result. A judged query set must
compare lexical-only, semantic-only, default RRF, and a small parameter grid.

## Filters

`search_slack` supports:

- workspace, channel, and author filters using stable source identifiers;
- inclusive start and end timestamps in Unix epoch microseconds;
- bounded result limits;
- an opaque pagination cursor.

Filters apply independently to each retriever before fusion. Discover valid
scopes with `list_slack_scopes` rather than guessing identifiers from labels.

## Pagination

The opaque cursor encodes the artifact identity, a request fingerprint, and an
offset. It is validated on reuse.

A cursor is rejected when:

- a different artifact is published;
- query text or mode changes;
- a filter changes;
- it is malformed or its offset is invalid.

Restart pagination without the cursor after publication or request changes.

## Message and thread expansion

Search ranks atomic messages. Context is fetched only for promising results:

- `get_slack_message` returns an exact message and optional bounded chronological
  neighbors from the same channel;
- `get_slack_thread` returns the selected thread chronologically.

Channel neighbors are not necessarily part of the same discussion. Use thread
expansion before making claims about thread context or chronology.

## Interpreting results

- BM25, cosine, and RRF scores are ranking signals, not probabilities.
- A high semantic score does not prove factual equivalence.
- No result does not prove absence; filters, archive coverage, deletion, empty
  text, naming, and spelling can hide relevant messages.
- Preserve source metadata and permalink where recipients have appropriate
  access.

## Observed retrieval latency

Eight representative queries with three iterations each produced:

| Mode | Requests | p50 | p95 | Maximum |
|---|---:|---:|---:|---:|
| Lexical BM25 | 24 | 70.62 ms | 79.10 ms | 84.05 ms |
| Semantic exact cosine | 24 | 219.67 ms | 259.97 ms | 301.60 ms |
| Hybrid RRF | 24 | 266.94 ms | 309.69 ms | 329.19 ms |

These are latency measurements, not human relevance results. See
[[Testing and Benchmarks|Testing-and-Benchmarks]].
