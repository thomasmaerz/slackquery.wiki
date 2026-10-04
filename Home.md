# slackquery

<p align="center">
  <strong>Private-archive search with reproducible embeddings, immutable DuckDB artifacts, and MCP.</strong>
</p>

<p align="center">
  <img alt="Search: Hybrid" src="https://img.shields.io/badge/search-hybrid-4c8bf5">
  <img alt="Storage: DuckDB" src="https://img.shields.io/badge/storage-DuckDB-fff000?logo=duckdb&logoColor=111">
  <img alt="API: MCP" src="https://img.shields.io/badge/API-MCP-7c3aed">
  <img alt="Orchestration: Dagster" src="https://img.shields.io/badge/orchestration-Dagster-654ff0">
</p>

Slackquery turns a canonical Slack archive into a read-only search service. It
projects active messages, creates content-addressed embeddings, builds validated
and checksummed search artifacts, then exposes bounded retrieval tools over MCP
Streamable HTTP.

> [!IMPORTANT]
> Slackquery is a search layer, not a Slack ingestion system. The canonical
> archive remains owned by the upstream ingestion pipeline and is mounted
> read-only.

## Architecture at a glance

```mermaid
flowchart LR
    A["Canonical archive\nread-only"] --> B["Projection + durable state"]
    B <--> C["Verified embedding service"]
    B --> D["Immutable DuckDB artifact\nFTS + vectors"]
    D --> E["Atomic publication"]
    E --> F["MCP Streamable HTTP"]
    G["Dagster reconciliation"] --> B
    G --> D
```

The mutable pipeline and read-only serving path are deliberately separated. A
failed projection, embedding batch, or candidate build cannot modify the artifact
currently serving queries. See [[Architecture]].

## Feature summary

| Area | Capability |
|---|---|
| 🔎 Retrieval | DuckDB FTS/BM25, exact cosine similarity, and reciprocal rank fusion (RRF) |
| 🎯 Filtering | Workspace, channel, author, and inclusive timestamp constraints |
| 🧵 Context | Exact-message lookup, bounded channel context, and chronological thread expansion |
| 🧬 Embeddings | Pinned model identity, deterministic transforms, content-addressed resumability |
| 📦 Publication | Immutable artifacts, fresh-process validation, checksums, atomic selector updates |
| ⚙️ Operations | Dagster assets, blocking integrity checks, scheduled reconciliation, rollback retention |
| 🔌 Integration | Read-only MCP tools over Streamable HTTP with optional bearer authentication |

## Start here

| Goal | Guide | What it covers |
|---|---|---|
| 🧭 Understand the system | [[Architecture]] | Boundaries, data flow, artifact lifecycle, failure isolation |
| 🚀 Operate a deployment | [[Deployment and Operations|Deployment-and-Operations]] | Configuration, lifecycle, health, backup, rollback |
| 🧬 Validate vectors | [[Embeddings and Model Identity|Embeddings-and-Model-Identity]] | Generation identity, transformation contract, backend changes |
| 🔎 Understand ranking | [[Retrieval and RRF|Retrieval-and-RRF]] | BM25, exact cosine, RRF, filters, pagination |
| ⚙️ Monitor pipelines | [[Dagster Orchestration|Dagster-Orchestration]] | Assets, checks, schedule semantics, failure handling |
| 🔌 Connect a client | [[MCP Client Setup|MCP-Client-Setup]] | Streamable HTTP configuration, smoke tests, security |
| 🧪 Review evidence | [[Testing and Benchmarks|Testing-and-Benchmarks]] | Test scope, performance measurements, relevance gap |
| 🛠️ Resolve incidents | [[Troubleshooting]] | Symptom-led checks and safe recovery procedures |
| 🧠 Review tradeoffs | [[Design Decisions|Design-Decisions]] | Rationale, rejected alternatives, capability gates |

## MCP surface

| Tool | Purpose |
|---|---|
| `search_slack` | Search in `lexical`, `semantic`, or `hybrid` mode. |
| `get_slack_message` | Fetch one message and optional bounded same-channel context. |
| `get_slack_thread` | Fetch a thread in chronological order. |
| `list_slack_scopes` | Discover available workspaces, channels, and archive coverage. |

The server also exposes the `slackquery://guide` resource. Hybrid is the default
general-purpose mode; lexical search is best for exact strings, and semantic
search is useful for paraphrases. Expand context only after finding a promising
message.

## Current capability tiers

The tiers are evidence gates, not release labels.

| Tier | Status | Scope |
|---|---|---|
| **Bronze** | **Implemented; relevance promotion pending** | Message projection, one verified vector generation, immutable artifacts, FTS, exact cosine, baseline RRF, MCP tools, integrity checks, scheduled reconciliation, and rollback |
| **Silver** | **Foundations only** | Incremental embeddings and durable repair exist; judged contextual retrieval, file chunks, migration workflows, and quality regression gates remain open |
| **Gold** | **Future** | ANN, reranking, learned routing/fusion, blue-green serving, formal SLO ownership, and rehearsed disaster recovery require evidence and operational need |

Latency and throughput have been measured. Human-judged relevance has not, so no
claim is made that hybrid retrieval is better than either component retriever.
See [[Testing and Benchmarks|Testing-and-Benchmarks]].

## Operating principles

1. Keep the canonical archive read-only.
2. Treat vector identity as a complete contract, not a model-name string.
3. Build new artifacts; never mutate the published artifact in place.
4. Validate candidates through a fresh read-only connection before publication.
5. Treat ranking scores as ordering signals, not probabilities.
6. Preserve source access controls when exposing archived messages to clients.

---

**Next:** [[Deployment and Operations|Deployment-and-Operations]] ·
[[MCP Client Setup|MCP-Client-Setup]] · [[Troubleshooting]]
