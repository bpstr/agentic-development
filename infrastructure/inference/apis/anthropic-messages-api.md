# Anthropic Messages API

[Official Messages reference](https://platform.claude.com/docs/en/api/messages/create) · [Python SDK](https://github.com/anthropics/anthropic-sdk-python) · [Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)

The Messages API generates Claude responses from structured messages. Content is represented as blocks, which can include text, tool use, and supported media. A normal Messages integration owns its conversation history and any client-side tool execution.

## Minimal setup

Install `anthropic` in a Python environment. Configure `ANTHROPIC_API_KEY` and an available `ANTHROPIC_MODEL` in the backend environment:

```python
import os
from anthropic import Anthropic

client = Anthropic()
message = client.messages.create(
    model=os.environ["ANTHROPIC_MODEL"],
    max_tokens=256,
    system="Explain technical terms in one sentence.",
    messages=[{"role": "user", "content": "What is idempotency?"}],
)

print(message.stop_reason)
for block in message.content:
    if block.type == "text":
        print(block.text)
```

This performs a live request when run. The basic pattern places system instructions in top-level `system`; do not mechanically translate every provider's role array into this contract.

## Tool continuation

When a client tool is requested, an assistant content block identifies its `id`, `name`, and structured `input`. After execution, return a user content block of type `tool_result` with the matching `tool_use_id`. Include the assistant response in history before its result.

Inspect `stop_reason`: reaching an output limit differs from finishing a turn or requesting a tool. With [asynchronous client tools](../../tools/provider-tools/anthropic-tools.md#asynchronous-client-tool-results), available from December 9, 2026 on supported models, a turn can end before application work finishes; a later tool result resumes inference. Track open jobs independently. Async tool calls without message threads add no separate provider storage, but threads retain their existing non-ZDR policy, and async tools are not HIPAA eligible under the [current feature contract](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools). Preserve provider-required thinking and signature blocks without alteration during continuation.

Server tools execute through Anthropic's service, while client tools require application execution. Use the selected tool's own reference for versioned definitions, compatible models, and result handling. A model-generated description of success is not an operation receipt.

## Migration and provider tracing

The current [Claude model catalog](https://platform.claude.com/docs/en/models/overview) includes Opus 5.6, Sonnet 5.6 and Haiku 5.5. Do not automatically migrate a Messages request by changing the model ID alone. For [Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/overview), forced `tool_choice` options are rejected; thinking configuration and thinking block provenance also differ from Sonnet 5. For [Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/overview), revalidate token budgets and adaptive-thinking controls. Non-default sampling overrides are rejected by both. Preserve all provider-required thinking blocks and tool IDs rather than flattening the assistant message to text during multi-turn continuation.

The [OpenTelemetry API export](https://platform.claude.com/docs/en/manage-claude/opentelemetry) became generally available December 16, 2026 (the `telemetry-destinations-2026-08-11` header is no longer required) and can expose Messages model/server-tool spans and Managed Agents execution through provider-side tracing, complementary to client SDK spans. The service's content mode and trace propagation settings determine what is exported; see [agent observability](../../../operations/observability/agent-observability.md#provider-side-opentelemetry-export).

For Opus and Sonnet 5.6, preserve the signed reasoning prefix and use documented configuration updates rather than editing prior turns. Their thinking summaries are delayed until reasoning completes. Handle the new `schema_enforcement_failed` stop reason for strict tools or structured output, upgrade SDK union handling, and reject incomplete output before any side effect. See the [5.6 release notes](https://platform.claude.com/docs/en/release-notes/overview) and [Opus migration checklist](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide).

## API version 2026-10-21 migration

Anthropic released [API version `2026-10-21`](https://platform.claude.com/docs/en/api/migration-2026-10-21) on October 21, 2026. New major SDKs select it by default (for example, Python `anthropic>=2.0.0`, TypeScript SDK 1.0.0, and Go SDK 2.0.0); explicit HTTP clients send `anthropic-version: 2026-10-21`. This is a **breaking version boundary**, not just a model-ID update. Pin existing SDKs while migrating and test both request and continuation histories before switching production traffic.

For `/v1/messages`, token counting, and Message Batches, the new version rejects `temperature`, `top_p`, and `top_k` **even when set to their former defaults**; remove them or retain the old API version. Direct `document` blocks in assistant messages and nonempty `citations` arrays on user text blocks also yield 400 errors. Document input belongs in user messages; assistant citations returned by Claude remain valid to replay. The SDK major updates separately change types, authentication and tool-runner behavior; consult the [official SDK migration checklist](https://platform.claude.com/docs/en/api/migration-2026-10-21#sdk-and-cli-changes), rather than upgrading dependencies blind.

On Amazon Bedrock, the new version is available only for Claude 4.7 or newer. Older Bedrock model calls must keep the previous API/SDK version unless the model is migrated first. Preserve the effective API version, model, SDK, and gateway in diagnostics when investigating a new 400 or changed output.

## Message threads for long agent loops (beta)

[Anthropic message threads](https://platform.claude.com/docs/en/build-with-claude/message-threads) allow a Messages client to upload the complete history once and subsequently send only new turns. The beta requires `message-threads-2026-08-12` on every threaded request. The feature is available on the Claude API and the documented Anthropic-managed cloud deployments; check the host's coverage before assuming all Bedrock or Vertex calls support it.

Create with `thread: {"type": "create"}` and full `messages`, `system`, and `tools`; continue with `thread: {"type": "continue", "previous_message_id": response.id}` and only the new messages. Do not resend `system` or `tools` on continuation. Fixed request configuration is fingerprinted: incompatible changes fail instead of silently changing thread context.

The official Python SDK supports a helper, `client.beta.messages.thread(...)`, which manages continuation and in-memory replay. A lower-level example illustrates the wire contract; calls are billable if executed:

```python
import anthropic

client = anthropic.Anthropic()
first = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Which test should run first?"}],
    thread={"type": "create"},
    betas=["message-threads-2026-08-12"],
)
second = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Why that test?"}],
    thread={"type": "continue", "previous_message_id": first.id},
    betas=["message-threads-2026-08-12"],
)
```

**A thread is an optimization, not durable conversation storage.** It expires five minutes after its last stored request; data is deleted no more than one hour after last use. A `404 thread_not_found` requires recreating from the application's full saved history. The thread API offers no list, read, or delete operation; it is append-only, so compaction or changed setup requires creating a fresh thread. Streaming continuation should wait for the completed prior response. The SDK helper retains history only in process memory; persisting the source conversation is still your responsibility.

Threads do **not** change inference prices, rate limits, or automatically enable prompt caching. Combine with explicit [prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) where appropriate. **Threads are not eligible for zero data retention (ZDR) or HIPAA**. Check data policy before enabling a beta that stores prompt and tool context on provider infrastructure.

## Fable 5.2 preserved thinking and continuation

The [November 9, 2026 Fable 5.2 migration guidance](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2) makes the thinking-block **prefix check mandatory for all accounts** using `claude-fable-5-2` or `claude-mythos-5-2`: modifying earlier messages, tools, or system text while replaying a later signed thinking block returns HTTP 400. A documented `thinking-binding-controls-2026-08-01` beta control can `drop_block` rather than error, but dropped reasoning can raise token consumption. Preserve the original prefix whenever possible and start a fresh conversation when legitimately rewriting prior history.

These two models can read thinking blocks from other supported Claude models on specified platforms, but **other models cannot read their blocks**: on reverse model switches those blocks are dropped and the request may still succeed. Use model-aware history and tool-version validation, not a generic flattened message array. The legacy `computer_20251124` declaration fails for these models except on Bedrock; advisor-model restrictions also apply. See the [Anthropic provider guide](../../models/providers/anthropic.md#fable-52-and-mythos-52-migration-boundaries) for model eligibility, retention and cost boundaries.

## Resumable Messages (beta)

[Resumable Messages](https://platform.claude.com/docs/en/build-with-claude/resumption), released December 22, 2026, lets supported streaming requests continue an interrupted model turn rather than re-generating the partial output. Use `anthropic-beta: resumption-2026-10-08` and `resumption: {"type": "enabled"}`. On `max_tokens`, server timeout or `pause_turn`, inspect typed stop details for an available token; send the original request with all completed assistant blocks appended, the latest container ID if present, and `resumption: {"type": "enabled", "token": "..."}`. The official SDK streaming examples show how to aggregate complete blocks and handle incomplete ones separately. Tokens expire after 24 hours; earlier output is counted as input on each resumed request.

Keep incomplete streamed text for display or fallback, but do not append it as a complete signed block or execute a partially streamed tool call. Bound the total turn time, cumulative cost and number of resumptions, and keep tool execution receipts independently. A token may not be returned for every stop; handle that case without blindly replaying side effects. This is inference continuation, not a durable agent workflow or the five-minute message-thread optimization.
