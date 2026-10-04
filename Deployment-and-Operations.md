# Deployment and Operations

This guide uses generic paths and hostnames. Adapt them to your environment and
keep archived content on a trusted network.

## Deployment shape

| Service | Example |
|---|---|
| MCP endpoint | `https://slackquery.example.com/mcp` |
| Liveness | `https://slackquery.example.com/healthz` |
| Readiness | `https://slackquery.example.com/readyz` |
| Dagster UI | `https://dagster.example.com` |
| Embedding endpoint | `https://embeddings.example.com` |

These are documentation placeholders, not live services. Use TLS at the network
edge and private routing or equivalent access controls.

## Filesystem layout

| Setting | Example path | Access |
|---|---|---|
| `SLACKQUERY_CANONICAL_DB` | `/srv/slackpipe/data/slackpipe.duckdb` | Read-only |
| `SLACKQUERY_STATE_DB` | `/srv/slackquery/state/slackquery.duckdb` | Pipeline read/write |
| `SLACKQUERY_ARTIFACT_DIR` | `/srv/slackquery/artifacts` | Builder/publisher read/write |
| `SLACKQUERY_CURRENT_LINK` | `/srv/slackquery/artifacts/current.duckdb` | Service read-only |
| `SLACKQUERY_DUCKDB_EXTENSION_DIR` | `/srv/slackquery/extensions` | Shared extension cache |

Keep canonical data, mutable state, immutable artifacts, and the extension cache
on separate mounts or with explicit permissions. Never grant Slackquery write
access to the canonical database.

## Initial setup

From the project root:

```bash
cp .env.example .env
uv sync --extra dev
uv run slackquery embedding-status
```

Configure at least the canonical database, state database, artifact directory,
extension directory, selected embedding backend, private embedding URL, and the
expected model revision. Store an optional bearer token in a secret manager or
protected environment file; do not commit it.

## Manual lifecycle

### Project and embed

```bash
uv run slackquery project
uv run slackquery embed
```

For bounded maintenance work:

```bash
uv run slackquery embed --max-items 1000
```

Projection and embedding mutate only Slackquery state. Embedding work is leased,
checkpointed, and resumable.

### Build, validate, and publish

```bash
uv run slackquery build

ARTIFACT=/srv/slackquery/artifacts/search-CANDIDATE.duckdb
uv run slackquery validate --checksum "$ARTIFACT"
uv run slackquery publish "$ARTIFACT"
```

Replace `search-CANDIDATE.duckdb` with the candidate emitted by the build
command. Build fails when current-generation vector coverage is incomplete.
Publication accepts only an artifact inside the configured artifact directory,
repeats validation, and updates the selector atomically.

### Run the MCP server

```bash
uv run slackquery run --host "$SLACKQUERY_BIND_ADDRESS" --port 8080
```

Terminate TLS and authentication at a trusted proxy if those controls are not
provided directly by the process. Bind beyond loopback only when network policy
is in place.

## Container deployment

```bash
docker compose up --build slackquery
```

A hardened deployment should:

- mount the canonical archive read-only;
- mount state, artifacts, and extensions separately;
- use a read-only container root and a dedicated temporary filesystem;
- drop Linux capabilities and enable `no-new-privileges`;
- run as a non-root service account;
- expose the MCP port only through an approved network path;
- inject tokens through the platform secret facility.

DuckDB FTS must be available in the configured extension directory to both the
builder and MCP runtime. Do not rely on a writable default home directory in a
read-only container.

## Health and readiness

```bash
curl -fsS https://slackquery.example.com/healthz
curl -fsS https://slackquery.example.com/readyz
```

- `/healthz` reports HTTP-process liveness and configuration. It does not prove
  that the embedding backend can answer a request.
- `/readyz` resolves and opens the selected artifact read-only, then reads its
  metadata. It returns `503` when no usable artifact is published.

Semantic and hybrid searches can fail when the embedding endpoint is unavailable
even while readiness is healthy. Monitor that dependency separately.

## Authentication and exposure

Set `SLACKQUERY_BEARER_TOKEN` to require `Authorization: Bearer ...` on MCP
requests. Health endpoints may remain unauthenticated for probes.

- Keep tokens in a protected secret facility.
- Do not include token values in Git, wiki pages, shell history, or logs.
- Apply least-privilege network policy and preserve Slack-equivalent access
  controls downstream.
- Do not expose archived workspace content to the public Internet by default.

## Rollback

1. Select a retained known-good artifact and matching manifest.
2. Validate it with `slackquery validate --checksum`.
3. Publish it with `slackquery publish`; do not edit the selector manually.
4. Verify `/readyz` and smoke-test lexical, semantic, and hybrid modes.
5. Pause or remediate scheduled reconciliation if it would immediately replace
   the rollback.

Rollback changes serving selection only. It does not mutate canonical data or
erase newer enrichment state.

## Backup and recovery

- Back up the state database only while no writer is active.
- Preserve the current artifact/manifest and at least one prior known-good pair.
- Treat artifacts as derived and rebuildable.
- Treat state as rebuildable but expensive because it contains durable vectors
  and retry history.
- Back up the canonical archive under the upstream ingestion system's policy.
- Test restore procedures in an isolated environment.

## Routine operational checks

- Verify Dagster daemon and code-location health.
- Confirm recent schedule ticks launched successful runs.
- Compare active projection, successful vector, artifact document, and artifact
  vector counts.
- Confirm the blocking integrity check passed before publication.
- Probe `/healthz` and `/readyz`.
- Run `embedding-status` after backend or model changes.
- Monitor artifact disk use and retention.
- Track latency against [[Testing and Benchmarks|Testing-and-Benchmarks]].

See [[Dagster Orchestration|Dagster-Orchestration]] and [[Troubleshooting]].
