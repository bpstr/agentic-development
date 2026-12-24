# Agent observability

Observability makes an agent's behavior explainable from recorded execution evidence. It connects user requests, model calls, retrieval, tools, state transitions, and final outcomes. Text transcripts alone omit queueing, failed attempts, permission checks, and actions that committed before a response failed.

Use complementary signals: traces reconstruct a particular execution; metrics show workload distributions; logs record diagnostic events. [OpenTelemetry's signals](https://opentelemetry.io/docs/concepts/signals/) provide a framework-independent foundation. Add application identifiers such as run ID and prompt revision so a failed task can be traced across services.

For example, a support assistant might acknowledge instantly but take twenty seconds to finish. A useful view shows queue delay, two model calls, a slow account lookup, and response delivery. An overall “agent duration” cannot identify which dependency needs attention.

Define the outcomes operators need to distinguish: completed, failed, awaiting input, approval required, cancelled, and budget exhausted. Record both attempted and completed effects; they answer different questions during an incident.

Choose payload capture deliberately. Prompts, retrieved documents, and tool results may contain private content. Redaction, access control, retention, sampling, and exporter capacity are part of the design. Observability can explain recorded operations; it cannot reveal unexposed provider internals or prove semantic correctness without outcome evaluation.

## Provider-side OpenTelemetry export

Anthropic's [OpenTelemetry export](https://platform.claude.com/docs/en/manage-claude/opentelemetry) became generally available December 16, 2026 for the Messages API and Claude Managed Agents; the telemetry destinations beta header is no longer required. SDK tracing captures client requests and client-run tools; API-side tracing can add internal model requests, server tools, and Managed Agents turns. Combining them produces a more complete trace, but **request, model, and server spans may report the same token usage**, so aggregating every span's usage double-counts spend. Follow the provider's documented counting rules and reconcile to authoritative billing records.

API traces require a configured destination and appropriate console permissions; SDK traces require tracer setup in the client. Link request traces through W3C `traceparent` where supported, noting Claude Platform on AWS may emit separate API traces. The default `metadata_only` export excludes prompt/response bodies, while full-content capture expands sensitive-data exposure and can be truncated by size limits. Sampling, provider delivery failures, privacy, and retention remain application responsibilities. Provider telemetry is diagnostic evidence, not a guarantee that a business operation committed.

## Historical usage and cost reconciliation

Anthropic's [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api) is a beta for organization-level historical billing analysis. It provides `GET /v1/organizations/analytics/usage` and `/cost`, using `anthropic-beta: analytics-usage-cost-2026-08-24` plus `anthropic-version`. Query usage or USD costs by model, workspace, API key, or actor using an authorized organization-level credential. The old [Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api) still exists but is not the recommended starting point for new integrations.

Do not adapt legacy reporting code by changing only the endpoint: results use rows grouped by dimensions, optional `time_bucket_width` rather than legacy `bucket_width`, and pagination counts rows rather than time buckets. Analytics data usually refreshes within four hours and can take up to 24 hours; it **cannot** replace per-run latency, tool traces, or near-real-time spend controls. Reconcile historical reports against authoritative billing with clear time windows and avoid summing overlapping request/model/server span usage as independent charges.

## OpenAI provider health alerts

OpenAI [health alerts](https://developers.openai.com/api/docs/guides/health-alerts), released December 3, 2026, provide configurable organization/project rules for HTTP error rates, token-weighted prompt cache hit rates, approaching rate limits, and Fast-to-Standard capacity fallback. These are aggregate provider measurements, not end-to-end agent success indicators. Error/cache/fallback windows require minimum traffic; missing or insufficient data does not establish recovery. Alert and recovery evaluations are asynchronous.

The Admin API exposes rules at `/v1/organization/health/alert_rules` and `/v1/organization/projects/{project_id}/health/alert_rules`. Thresholds use fractions (0.05 means 5%); updates and deletions use the retrieved rule version to prevent overwriting concurrent changes. Email and eligible webhook delivery report transitions. Webhooks carry a notification ID; retrieve the measurement, threshold, scope, and evaluation window with an organization Admin API key, even for project-owned notifications. Keep that key in a restricted operational service, verify webhook authenticity and deduplicate events, and correlate the affected traffic with application traces. Separate spending alerts from operational health rules.

For Claude Enterprise reports, the [December 22, 2026 release notes](https://platform.claude.com/docs/en/release-notes/overview) require analytics consumers to accept null `model`, `product` and `context_window` dimensions for data from November 1, 2026 onward. Some previously month-end costs now appear earlier in the month; re-fetch November and December and replace saved report rows rather than adding the revised totals to old snapshots. Preserve unknown dimensions instead of coercing them to a guessed model.
