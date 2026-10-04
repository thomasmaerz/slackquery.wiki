# Architecture

Slackquery separates canonical ingestion, mutable enrichment, immutable serving
artifacts, and read-only retrieval. This provides a clear validation boundary and
prevents query traffic from contending with pipeline writes.

## System topology

```mermaid
flowchart TB
    subgraph Source["Canonical layer"]
      CDB["Canonical DuckDB\nread-only"]
    end

    subgraph Pipeline["Slackquery pipeline"]
      P["document_projection"]
      E["message_embeddings"]
      B["artifact_candidate"]
      K["candidate_integrity\nblocking check"]
      U["published_artifact"]
      SDB["Mutable state DuckDB"]
    end

    subgraph Models["Embedding transport"]
      MODEL["Verified local or private endpoint"]
    end

    subgraph Serving["Read-only serving"]
      ART["Versioned DuckDB artifacts"]
      CURRENT["current.duckdb selector"]
      MCP["MCP Streamable HTTP"]
    end

    CDB -->|"ATTACH READ_ONLY"| P
    P --> SDB
    SDB --> E
    E <--> MODEL
    E --> SDB
    SDB --> B
    B --> ART
    ART --> K
    K --> U
    U --> CURRENT
    CURRENT -->|"fresh read-only connection"| MCP
```

## Data flow

### 1. Deterministic projection

Projection attaches the canonical database read-only, verifies its supported
schema, and materializes a stable message view in Slackquery state. A projected
row contains source identifiers, display metadata, thread fields, microsecond
timestamps, lexical text, embedding text, a content hash, permalink, and active
or tombstoned state.

The embedding text recipe is structured rather than raw message text alone:

```text
workspace: <workspace label>
channel: <channel label>
author: <display label>
message: <message text>
```

Deleted messages and rows without searchable canonical text are excluded from
new serving artifacts.

### 2. Durable embedding state

The state database stores:

- projected documents and source watermarks;
- embedding-generation identity and configuration;
- per-document claims, attempts, leases, errors, and vectors;
- artifact build history, paths, checksums, and statuses.

Embedding work is content-addressed by source version, text hash, and generation.
Completed vectors therefore survive worker restarts and no-change reconciliation.

### 3. Immutable artifact build

A build starts only when every active projected document has a successful vector
for the selected generation. The candidate contains:

- `search_documents` for active message metadata and text;
- `document_vectors` with one normalized fixed-width vector per document;
- `artifact_metadata` describing schema, generation, watermark, counts, build
  time, and FTS configuration.

DuckDB FTS indexes lexical text with lowercase and accent normalization, without
stemming or stopword removal. The candidate is checkpointed, opened through a
fresh read-only connection, validated, renamed, made read-only, checksummed, and
paired with a manifest.

### 4. Atomic publication

Publication validates the artifact and manifest again, then atomically replaces
the `current.duckdb` relative symlink. The selector changes; the artifact itself
does not. Retention keeps multiple known-good versions so an operator can roll
back without rebuilding.

### 5. Read-only retrieval

The MCP process resolves the selector and opens a fresh read-only DuckDB
connection. It does not write pipeline state, mutate artifacts, or expose
arbitrary SQL or filesystem access. Semantic and hybrid requests call the
verified embedding endpoint only to create the query vector.

## Ownership boundaries

| Component | May read | May write |
|---|---|---|
| Upstream ingestion | Canonical sources and database | Canonical database |
| Projection and embedding | Canonical database, Slackquery state | Slackquery state only |
| Artifact builder | Slackquery state | New candidate, manifest, build status |
| Publisher | Validated candidates and state | Selector, publication status, retention deletes |
| MCP service | Published artifact, query-embedding endpoint | No database writes |

## Search response provenance

Search results carry stable source references, display metadata, timestamp,
thread reference, message text, permalink, component ranks/scores, and fused
score. Responses also identify the immutable artifact that answered the request
and may include an opaque cursor bound to that artifact and request.

## Failure isolation

- Model or worker failure leaves completed vectors and the published artifact
  intact.
- Candidate build failure never changes the current selector.
- Integrity-check failure blocks publication.
- An absent or broken selector causes readiness to fail instead of serving
  partial state.
- Retained, checksummed artifacts support controlled rollback.

At the current tens-of-thousands-of-documents scale, exact cosine scan remains a
simple deterministic baseline. See [[Retrieval and RRF|Retrieval-and-RRF]] and
[[Design Decisions|Design-Decisions]].
