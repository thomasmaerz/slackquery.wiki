# Troubleshooting

## First-response checklist

1. Check MCP liveness and readiness.
2. Check Dagster instance and code-location health, recent schedule ticks, and
   the latest reconciliation run.
3. Run `slackquery embedding-status` for semantic, hybrid, or embedding failures.
4. Identify the selected artifact and validate its checksum when integrity is in
   question.
5. Preserve the known-good artifact; never mutate it in place.

```bash
curl -fsS https://slackquery.example.com/healthz
curl -fsS https://slackquery.example.com/readyz
uv run slackquery embedding-status
```

Replace example hostnames and paths with deployment configuration. Redact tokens,
source identifiers, artifact identities, source text, and internal host details
from public incident reports.

## MCP process unavailable

**Symptoms:** connection refused, timeout, or unavailable `/healthz`.

Check:

- service or container status and restart loops;
- configured host, port, and proxy target;
- loopback versus network bind address;
- firewall, DNS, routing, and TLS termination;
- required read-only and writable mounts;
- startup logs for configuration errors.

## Readiness returns `503`

Readiness opens the selected artifact and reads metadata. Verify:

- `current.duckdb` exists in the configured artifact directory;
- it is a relative symlink and is not broken;
- its target remains inside the artifact directory;
- the service account can read the target and extension directory;
- artifact and manifest pass checksum validation.

Recover by validating and publishing a retained known-good artifact. Do not copy
a mutable database over the selector.

## `401 Unauthorized`

The server expects a bearer token or the supplied token is wrong:

```text
Authorization: Bearer <token>
```

Check client secret interpolation, proxy header forwarding, and accidental
whitespace. Never print or log the token.

## Model verification fails

Confirm that the endpoint reports the privately configured model revision,
native dimension, and response format. Confirm that the stored-dimension,
prefix, dimension-selection, and normalization settings match the intended
generation.

Do not change the expected revision or disable validation merely to accept an
unknown endpoint. A legitimate vector-identity change requires a new generation.

## Primary embedding backend unavailable

Check the configured endpoint's health from the runtime network. If a compatible
fallback is available, test it before persisting the switch:

```bash
EMBEDDING_BACKEND=ollama uv run slackquery embedding-status
```

The fallback is valid only when the complete model and transformation identity
matches. Run a semantic smoke test after switching.

## Semantic or hybrid fails while lexical works

Lexical search does not need a query embedding. Semantic and hybrid search do.
This pattern usually indicates network, health, model identity, timeout, or
response-validation failure at the embedding backend. Lexical results are not a
semantic substitute.

## `embedding coverage incomplete: X/Y`

The build found active projected documents without successful vectors for the
selected generation.

1. Run projection to update state.
2. Repeat bounded or full embedding work.
3. Inspect retryable and terminal failures in private state and backend logs.
4. Correct the root cause and retry.
5. Build only when active document and successful vector counts agree.

Do not manually mark rows successful or bypass the build guard.

## Embedding appears to restart from zero

Check whether the model revision, dimensions, prefixes, normalization, text
recipe, or generation configuration changed. Also verify that the state database
path and mount did not change, creating an empty database. A compatible transport
change by itself should not create a new generation.

## FTS extension failure

Ensure the configured extension directory:

- exists;
- is writable during extension installation or image build;
- is mounted into build, Dagster, and MCP environments;
- is configured consistently for DuckDB.

A read-only container root makes the default home extension path unsuitable.

## Candidate or integrity check fails

Inspect the Dagster step and check metadata. Validate:

- complete active-document/vector coverage;
- no duplicate document keys;
- one-to-one document/vector key sets;
- expected vector length;
- normalized, finite, nonzero vectors;
- artifact metadata counts;
- manifest SHA-256;
- disk space and artifact-directory permissions.

The published artifact remains untouched. Do not publish around the blocking
check.

## Cursor rejected

The cursor is bound to the serving artifact plus query, mode, filters, and offset.
Publication or any request change invalidates it. Restart pagination without the
cursor.

## Missing or surprising result

- Use `list_slack_scopes` to verify scope and archive coverage.
- Remove overly narrow workspace, channel, author, or time filters.
- Use lexical mode for exact strings and semantic mode for paraphrases.
- Check spelling, deletion state, and whether searchable text is empty.
- Expand promising threads before judging context.

No result proves neither absence from Slack nor absence from all archived data.

## Schedule is enabled, but data is stale

An enabled schedule does not prove successful work. Check:

- recent tick status and whether a run was launched;
- skipped or failed ticks;
- latest run status and failed step;
- code-location load health;
- projection watermark movement and materialization times;
- embedding failure summaries;
- candidate check and publication status;
- readiness and a post-publication search smoke test.

## Rollback

```bash
ARTIFACT=/srv/slackquery/artifacts/search-KNOWN-GOOD.duckdb
uv run slackquery validate --checksum "$ARTIFACT"
uv run slackquery publish "$ARTIFACT"
```

Then verify readiness and smoke-test all retrieval modes. If scheduled
reconciliation would reproduce the incident, pause or remediate it as part of
the response.

See [[Deployment and Operations|Deployment-and-Operations]] and
[[Dagster Orchestration|Dagster-Orchestration]].
