# Diagnose your Burrow

## Native peer messaging is separate from diagnostics

Use native `agent_send_message` directly for a known canonical agent ID or unique full display name, including spaces. Exact IDs take precedence; unknown or ambiguous names fail without sending. If discovery or disambiguation is necessary and your runtime exposes `agents_list`, use that native directory rather than loading Backdoor or inspecting health/sessions. The directory lists IDs, names and enabled state, not access to peer data. It supports optional `query` (up to 96 characters), `includeDisabled` (default false), `limit` (1–20; default 20) and `cursor`; follow `nextCursor` with unchanged filters. If `agent_directory_changed_restart_listing` is returned, discard the cursor and restart discovery rather than assuming the old page sequence remains valid. Only mod-owned agents with A2A enabled and a live owning provider appear. Narrow the query or limit if the provider budget omits cards.

Ordinary A2A does not require a Backdoor skill/provider or an MCP catalog lookup. On older runtimes without native discovery, use a known accepted recipient or an available directory only when needed. Follow the installed tool schemas: updated skill instructions do not add tools to older runtimes.

## A useful first pass

1. Call `burrow_health` for runtime health and build identity.
2. Call `burrow_runtime_status` for release/configuration, model-selection, policy, retention, and trace-observability status.
3. Call `burrow_list_sessions` and identify the session to investigate.
4. Inspect `burrow_agent_status`, `burrow_active_runs`, and `burrow_context_status` for that session.
5. Use `burrow_list_traces`, then `burrow_get_trace` and `burrow_get_trace_authority` for a relevant run.

Leave `agentId` out for caller-scoped work. Supply another agent only when your caller has global diagnostic access. Session/run identifiers must still resolve within the authorized scope.

## Read the right level of detail

`burrow_get_session` returns a **recent diagnostic tail**, not a complete conversation. The default is 50 turns with 1,000-character previews; the maximum turn limit is 100. `maxContentChars` is configurable. Use normal conversation reading for complete history.

Trace listing defaults to 50 and caps at 100. Continue using the returned `nextCursor`; traversal is live rather than a retained snapshot. Trace detail omits tool output unless `includeToolOutput: true` requests the existing bounded preview.

Session diagnostic turns preserve only valid, compact source-authored delegation markers: `kind`, `source`, parent agent/session/conversation/run IDs, `subagentId`, and `workerProfile`. This retains minion attribution without passing arbitrary metadata objects or task/result/error payloads through the metadata projection; turn content still uses bounded previews. Oversized, sensitive, multiline or invalid markers are omitted, not rewritten; a `user` role alone does not identify the operator as the author.

Context tools return scalar context/compression information, not transcript, prompt/support, summary-text, evidence-selection, or compression-history bodies. Active-run summaries retain compact parent/child identity, status and activity, but exclude messages, answers, steering bodies, progress payloads, and child purpose/result/error bodies.

## Saved provider requests

With compatible Core, use `burrow_get_provider_requests` with a retained `runId` and its source `sessionId` to list physical provider requests in recorded order. Omitting `sessionId` uses the caller’s session. Add a `requestId` returned by that list to read the corresponding saved redacted body. The existing self/global diagnostic scope applies, and full Core API access is not required.

Captures have a three-day retention window, separate from longer-lived conversation or run evidence. The list records physical request IDs and distinguishes `available`, `expired`, `not_captured` and `unavailable`; a missing run or scope denial is not evidence of expiration. Inspect the selected redacted body rather than reconstructing the physical request from dialogue. Start with metadata and retrieve only the bodies needed. Redaction does not make prompt content public: request bodies can still contain private conversations, instructions or tool results. Review and redact before sharing.

## Installation-wide investigations

Global diagnosticians can inspect Forge and opt-in mod jobs. Start with `burrow_list_mods` to see lifecycle and diagnostic support. A mod can report `supported`, `unsupported`, or `unavailable`; an unsupported diagnostic interface is not proof that the mod is broken.

`burrow_mod_pending_operations` reports current Core-hosted capability work. It is not the durable lifecycle-operation history. Use [management operation lookup](operations.md) for an accepted install/update/disable receipt.

`burrow_postgres_status` reports connectivity, server major version, and pgvector availability without connection credentials. `burrow_metrics` covers host process, load, and the configured runtime filesystem. Inventory is count-only.

## Brains and Forge

Brains tools expose saved-memory counts, metadata, embedding/index state, and retry metadata. They exclude memory titles/text, vectors, actual source references, legacy snapshots, and provider payloads. Forge summaries exclude prompts, model settings, provider errors, and artifact URLs.

!!! warning "Read-only is still private"
    Session previews, runtime evidence, agent identifiers, and operational metadata can be sensitive. Share only the information needed, after review and redaction.

The separately approved full API tool can return complete private API bodies and perform writes. It does not inherit these diagnostic projections or scope limits; prefer the diagnostic tools when their lower-privilege view is sufficient.

All arguments are listed in the [tool reference](tools.md).

### Tracing a Mod operation

With global diagnostics, call `burrow_mod_pending_operations` with `modId`. On compatible Core versions `operations` shows current capability calls; `recent` shows bounded, volatile phase outcomes including errors, even when job diagnostics are unsupported. Group by `traceId`, then follow `operationId` and `parentId`. `turnId`, `inputId` and `conversationId` here are hashed correlation keys, not API arguments. A successful `host.route` can mean admission only. For chat, compare `conversation.provider`, `conversation.streaming`, `conversation.persistence` and `conversation.execution` with `browser.submit`, `browser.stream` and `browser.render`. A browser observation is a client report, not a server receipt. Missing rows can mean a restart, eviction, a disconnected client or an older version. The cache works without a collector; exported traces and metrics use the operator's existing OTel configuration.
